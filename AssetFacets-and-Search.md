---
Summary: The metadata + retrieval surface for [[Asset]]. `Facets` is a JSONB record with cross-category fields (theme, art_style, material, color_palette, tags, placement, etc.). Postgres maintains a weighted `tsvector` derived from name/description/tags/type via trigger; trigram similarity on name catches typos; JSONB operators (`->>` equality, `?|` tag intersection) filter facets. `IAssetRepository.search(SearchQuery)` is the single retrieval entrypoint and the only place these mechanisms compose.
Tags: #asset #facets #search #postgres #full-text #atlasforge
---

# AssetFacets-and-Search

## The Facets record

`Facets` is a typed JSONB document declared in `packages/schema/src/domain/Asset.ts`:

```ts
interface Facets {
  type?: string;
  theme?: Theme;                              // Fantasy, Medieval, Sci-Fi, ...
  art_style?: ArtStyle;                       // Realistic, Painterly, Pixel, ...
  material?: string[];                        // ['wood', 'iron']
  color_palette?: string[];                   // ['#a83232', '#1a1a1a']
  tags?: string[];                            // generated (see below)
  size?: SizeCategory;                        // xs|s|m|l|xl|h|g
  wall_type?: 'wooden'|'stone'|'brick'|'magic'|'natural';
  door_type?: 'wooden'|'portcullis'|'stone';
  tileable_type?: 'fence'|'hedge'|'cliff'|'cave'|'natural'|'crop';
  placement?: {
    facing_direction?: 'bottom'|'top'|'left'|'right';
    rotation_support?: 'free'|'cardinal'|'none'|'flip_only';
    wall_attached?: boolean;
  };
}
```

Typed-but-JSONB: adding a new field is non-breaking at the schema level. The structural type lets TypeScript callers narrow safely; the JSONB storage lets Postgres index and query without ALTER TABLE.

`facets.tags` is **derived** — migration 023 backfills `tags` as a lowercased, deduplicated union of every scalar facet field (theme, art_style, type, wall_type, door_type, tileable_type) plus every element of `material[]` and `color_palette[]`. New generated rows get the same union in application code — `buildSearchTags()` in `packages/asset-infra/src/AssetPersister.ts`; the `search_text` trigger only re-indexes `tags`, it never derives them (user uploads via the ingest worker keep whatever `tags` were declared).

## The search_text tsvector

Migration 004 declares an `update_asset_search_text()` trigger function (trigger `assets_search_text_update`). On every INSERT/UPDATE of `name | description | facets`, Postgres rebuilds the `search_text tsvector` column from a weighted concatenation:

```
search_text :=
  setweight(to_tsvector('english', name),                'A')   -- highest
| setweight(to_tsvector('english', description),         'B')
| setweight(to_tsvector('english', facets.tags joined),  'C')
| setweight(to_tsvector('english', facets.type),         'C')
```

The weight letters drive `ts_rank_cd`. The trigger fires `BEFORE INSERT OR UPDATE OF name, description, facets` — no application code ever sets `search_text` directly; it's a computed column maintained at write time.

## Indexes (migration 003)

| Index | Type | Purpose |
|---|---|---|
| `idx_assets_search` | GIN(`search_text`) | Full-text retrieval |
| `idx_assets_facets` | GIN(`facets jsonb_path_ops`) | Containment-only — `@>` (`jsonb_path_ops` does not serve `?`/`?|`/`?&`, nor the `->>`/`?|` predicates `search()` actually emits) |
| `idx_assets_name_trgm` | GIN(`name gin_trgm_ops`) via `pg_trgm` | Fuzzy / typo-tolerant |
| `idx_assets_category`, `idx_assets_owner`, `idx_assets_visibility`, `idx_assets_pack` | btree | Filter columns |
| `idx_assets_not_deleted` | partial: `WHERE deleted_at IS NULL` | Soft-delete skip |
| `idx_assets_hash` | btree(`hash_sha256`) | Duplicate detection |

`pg_trgm` is enabled at the database level. The trigram index is the difference between "did you mean 'barrell'?" working and not.

## SearchQuery shape

```ts
interface SearchQuery {
  query?: string;                  // free-text
  category?: AssetCategory[];      // OR-filter
  facets?: Partial<Facets>;        // AND-filter via JSONB
  perspectiveClasses?: PerspectiveClass[];  // declared, but search() ignores it
  packIds?: string[];
  paletteId?: string;              // restricts to palette membership
  status?: AssetStatus[];          // default ['Active']
  page: number; pageSize: number;
  sort?: { by: 'relevance'|'created'|'name', order: 'asc'|'desc' };
}
interface OwnedSearchQuery extends SearchQuery { userId: string }  // what the repo takes
```

`SearchQuery` is the client's filter shape and names no owner. `IAssetRepository.search` takes `OwnedSearchQuery`, so no caller can search without a user (orchestrator-jwt-trust PR-1). `POST /api/assets/search` fills `userId` from the verified JWT and builds the query field by field, so a body `ownerScope` or `userId` (mcp-server still sends `ownerScope`) is ignored. The UI `AssetServiceImpl` depends on `AssetRepositoryHttp`, whose `search(SearchQuery)` needs no user id.

## search() implementation

`AssetRepositoryPostgres.search(OwnedSearchQuery)` (`packages/asset-infra/src/`) builds the WHERE clauses incrementally:

1. `deleted_at IS NULL`, `owner_user_id = $1` (the caller), and `status = ANY($n)` are always applied (status defaults to `['Active']`). So is the **pack-version rule** (Dungeondraft Pack Imports AD9, E16, PR-8): an asset shows only when `pack_version = 'internal'` or it equals its pack's `packs.version`. Imported rows of an older pack version, and every row of an External pack whose first import has not completed (its `version` is empty until `finalize` sets it), stay out of selectors; `findById`/`findByIds` are not filtered, so maps keep the versions they placed.
2. `category` filter — if absent, the query auto-adds `category::text NOT IN ('ConceptArt', 'Intermediate')` so intermediate images stay out of library results (text cast tolerates DBs missing the enum value).
3. `packIds` adds `pack_id = ANY($n)` (another user's pack id matches nothing, since the owner filter always applies).
4. `paletteId` — subquery: `id IN (SELECT asset_id FROM palette_items WHERE palette_id = $n)`.
5. **Facet filters** use JSONB operators, only for `theme`, `art_style`, `type` (scalars via `facets->>'key' = $value`) and `tags` (`facets->'tags' ?| $tagArray`, any-match). Other facet keys are ignored. All facet filters AND together.
6. **Text search** combines full-text with trigram:
   ```sql
   ( search_text @@ plainto_tsquery('english', $q)
     OR similarity(name, $q) > 0.3 )
   ```
7. **Relevance ordering** when `sort.by === 'relevance'` and a query is present (otherwise `created_at DESC`):
   ```sql
   ORDER BY (ts_rank_cd(search_text, plainto_tsquery('english', $q)) * 2.0
             + similarity(name, $q)) DESC, created_at DESC
   ```

The count query runs in parallel with the page query (`Promise.all`). `SearchResult<T>` carries `items`, `total`, `page`, `pageSize`, and an optional `facetCounts: { facetKey: { value: count } }` for faceted-pivot UIs — currently always `{}` (TODO in `search()`).

## top_down_compatible (D-18 / migration 029)

A separate column, not a facet — boolean default TRUE, partial index on the FALSE branch only. The migration's heuristic backfill flips FALSE for name matches against `'%portrait%'`, `'%painting%'`, `'%picture frame%'`, `'%wall mural%'`, `'%ceiling mural%'`, `'%tapestry%'`. `findIncompatibleNamePatterns()` returns the FALSE rows' distinct lowercased names (LIMIT 1000; `[]` if the column is missing). Its consumer, the worker `TopDownReferencePhase` Stage 2b post-filter, was deleted with the worker map-forge surface (#613); the orchestrator's `readout` port does not call it, so it currently has no callers.

## Cross-domain consumers

- **[[MapItem-Hierarchy]]** carries `facets.placement.{facing_direction, rotation_support, wall_attached}` on the serialized `MapAsset`; the orchestrator's `resolveAssetInfo` reads `placement.wall_attached` + `size` for `compileRoom`, and the asset-manager `InspectorPanel` displays facing/rotation.
- **[[AgenticImageGenerationPipeline]]** the `assessIntent` activity produces an `IntentAssessment` whose facets flow into the gen prompt and are merged into the persisted Asset row by `AssetPersister`.
- `search()`'s only caller is the API (`AssetService.search` ← `POST /api/assets/search`); no generation pipeline dedupes via `search()` today (the worker `TopDownReferencePhase` → `AssetResolver` path was deleted in #613).
