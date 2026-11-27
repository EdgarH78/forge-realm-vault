---
Summary: The credit economy on an **owned double-entry ledger** (`packages/credits`, own Postgres database `atlasforge_ledger`). Callers submit chargeable events through four narrow interfaces and never name an account; a posting engine turns each event into balanced journal entries in the user's books and the Forge Realm's books, in one transaction. Each grant is its own account (a lot) with a 90-day expiry; spend draws oldest grant first, then Debt. Map Forge holds its estimate per run and settles at run end. AI provider cost (USD) is recorded per call, separately from the per-action credit charge. Paid Patreon charges arrive through an auth-database outbox drained by the orchestrator's `credit-outbox` Temporal Schedule (every 2h). Formance was removed in PR-15 (#724) — replaced, not fixed.
Tags: #service #credits #billing #ledger #double-entry #temporal #atlasforge
---

# CreditSystem

Source of truth for design: `.ai/features/forge-credits/erd.md` (ED numbers below) in the atlasforge repo.

## Interfaces (`packages/schema/src/domain/ledger.ts`)

Each interface reads or writes, never both (ED35). Contracts are immutable, validated factories in `packages/credits/src/ledger/contracts.ts` (ED47). Amounts are fixed-scale `Decimal` in `CREDIT` or `USD` (ED56).

| Interface | Kind | Methods |
|---|---|---|
| `IAccountInquiry` | Read | `getBalance` (spendable `amount`, `held`, per-grant total/used/remaining/expiry), `canAfford(userId, action, scope)`, `getActionCosts`, `estimateMapForgeCredits`, `estimateMapForgeHold`, `listOpenHolds`, `getTierAllotment` |
| `ICostRecorder` | Write | `recordCost(AiCost \| UserCharge)` |
| `IAccountManager` | Write | `transfer(Transfer)` — run holds and settles |
| `IAccountAdmin` | Write | `grantCredits`, `expireCredits(asOf)`, `clawbackCredits` |
| `ICostLedgerPolicy` | Pure | `mapCostToLedger(cost)` → balanced `LedgerEntry[]` |

`canAfford` takes the action and scope, not an amount: the ledger decides the price and where to look (the run hold for a `RunScope`, then grants). Callers never see accounts.

## Posting engine

One database transaction per event (ED14): insert the Event (its unique `idempotency_key` makes retries replay, ED21) → lock the involved accounts in ascending id order → resolve `AccountRole`s (user grants oldest first, run hold, Debt) to concrete accounts against the locked balances → create holding accounts for hold legs → write lines and update stored balances. Resolving roles after locking means concurrent charges can't draw the same credits. Journal entries are immutable (ED16); `UNIQUE (event_id, tenant_id)` allows one user entry and one Forge Realm entry per event (ED5).

## Data model (ledger database, migrations in `packages/credits/migrations/`)

`ledger.account` (tenant, code, type, currency, stored `balance`, JSONB `dimensions` with `expiresAt` / `runId` / `sourceAccountId`), `event`, `ai_call_cost`, `journal_entry`, `journal_entry_line`. Config tables: `action_costs`, `tier_credit_allotments` (keyed by forgerealm-auth tier names: non_patron, apprentice, journeyman, master), `provider_price` and `patreon_fee` (dated). Prices are tuned by changing rows. `ledger.user_tiers` exists but nothing writes it; auth owns membership state.

User accounts: one grant account per grant (`grant:<key>`), holding accounts (one per run per source grant), CreditsSpent, CreditsExpired (per expiry), Debt (one per user). `World` (one per currency, tenant `00000000-0000-0000-0000-000000000000`) is the mint source and has no stored balance (ED4). Forge Realm books (tenant `ffffffff-0000-0000-0000-000000000001`, moved by migration 004): `ai_cost`, `provider_payable`, `patreon_receivable`, `patreon_fees`, and per-user `deferred_revenue:` / `revenue:` / `breakage:<userId>`.

## Flows

- **Map Forge run** (`runId = generationId`): API `canAfford` pre-check (402) → planning charge `charge:<runId>:planning` on contract approval → hero/top-down charges per asset → hold `hold:<runId>` sized by `estimateMapForgeHold({ roomCount })` on plan approval (`CREDITS_EXHAUSTED` if unaffordable) → per-asset charges `charge:<runId>:<assetId>` draw hold, then grants, then Debt → settle `settle:<runId>` returns `Remaining` to source grants in a non-cancellable `finally`.
- **Standalone Asset Forge:** one `UserCharge` per persisted asset, no hold (ED9).
- **AI cost:** every LLM and image call records an `AiCost` priced by tokens from `provider_price` (image output tokens at their own rate, ED55), also written to `agent_runtime.actions.cost_usd`. A failed cost write is logged, never fails the activity (ED32).
- **Grants:** forgerealm-auth writes each paid Patreon charge to `forgerealm_auth.credit_outbox`; the orchestrator's `credit-outbox` Schedule (`drainCreditOutbox`, every 2h since retire-worker PR-6; was the worker's hourly poller) claims rows and calls `grantCredits` with the tier allotment, `funding = PatreonCharge` (gross from `amount_cents`), 90-day expiry. Grants pay down Debt first. Admin comp grants go through `POST /api/admin/credits/grants` (separate admin JWT, Argon2id passwords) and book no revenue.
- **Revenue:** a paid grant books receivable and Patreon fees against deferred revenue; spend moves deferred → revenue at the grant's USD per credit; expiry moves the remainder → breakage.
- **Access gate:** `apps/api/src/middleware/accessGate.ts` — a non-active patron with no unexpired credits is read-only (GETs and export allowed).

## Temporal seam

Ledger I/O happens only in activities (`apps/orchestrator/src/activities/credits/`); workflows stay deterministic ([[Temporal-Workflow-Activity-Boundary]]). Idempotency comes from the ledger's event keys, so a retried activity posts once. **User credit calls go through the API** (Orchestrator JWT Trust PR-3): `canAffordAction`, `chargeUser`, `holdRunCredits` and `settleRunCredits` call `POST /api/service/credits/{can-afford,charges,holds,holds/:runId/settle}` with a per-call service token; the API takes the user from the token `sub`, builds the `hold:`/`settle:` keys itself (`runHoldTransfer`/`runSettleTransfer` in `packages/credits`), requires charge keys to name the request's own run (or, standalone, an owned asset), and 404s a run the caller does not own, because ledger keys are global and a foreign request could otherwise claim them. HTTP 402/409/400-404 map back to `InsufficientCreditsError`/`IdempotencyConflictError`/`ValidationError`, so workflow failure types are unchanged. `estimateRunHold`, `recordAiCost`, expiry, the outbox drain and the maintenance sweeps keep direct ledger access (D4); the orphaned-hold sweep posts the same `runSettleTransfer`. Schedules registered by the orchestrator: `expire-cohorts-daily` (03:00), `settle-orphaned-holds-hourly` (:15, settles holds a hard-terminated workflow left open), `check-ledger-invariants-daily` (03:30, logs `ledger.invariant.violation` from `findLedgerViolations`). The orchestrator is not in the prod deploy pipeline yet, so these don't run in prod until it ships.

## Reads

`GET /api/credits/balance` returns `getBalance`; `userId` comes only from the JWT. `GET /api/admin/credits/balance/:userId` is the admin view.

## Cross-references
- [[Temporal-Workflow-Activity-Boundary]] — activities-only ledger I/O.
- [[Orchestrator-Service]] — hosts the credit activities and schedules.
- [[Orchestrator-Service]] — hosts the `credit-outbox` Schedule (Patreon grants), moved from [[Worker-Service]] in retire-worker PR-6.
- [[API-Service]] — balance, admin and 402 pre-check routes, and the `/api/service/credits/*` routes the orchestrator charges through.
- [[Deployment]] — `create-ledger-db` / `migrate-ledger` steps.
- [[Type-Discipline]] — Decimal rehydration at the Temporal/HTTP boundary.
