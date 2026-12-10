# Stabilizer

**Source:** `src/stabilizer/`

## Purpose

The off-chain fee-control loop. Each tick it finds every vault whose Manager is the FeeProxy, measures live gross APY, computes the performance fee that lands net APY on the vault's target, and calls FeeProxy `lock_fees`. It is the only component here that signs mainnet transactions with a hot key, so changes have direct financial effect on live vaults. Operator runbook: `docs/STABILIZER.md`.

## Gotchas & invariants

- **The default FeeProxy address is stale.** `FEE_PROXY_ADDRESS.mainnet` falls back to `CDEFLWJ…`, the address in `old.mainnet.contracts.bck.json`; `mainnet.contracts.json` holds `CBXBQ7SI…`. `monitor.sql` filters on the old one too. Without `FEE_PROXY_ADDRESS_MAINNET`, the bot targets the old proxy and reports zero managed vaults if the new one holds the Manager roles.
- **`DRY_RUN` is on unless `VAULT_OPS_DRY_RUN` is exactly `"false"`.** `"0"`, `"FALSE"` or anything else keeps it read-only.
- **A dry run still counts as `adjusted`.** `submit` returns `action: "adjusted"` with `txHash: "DRY_RUN"`, so `adjustmentsMade` is not a count of on-chain writes. Check `tx=` in the log line.
- **Testnet is dead code.** `FEE_PROXY_ADDRESS.testnet` is a placeholder string and `cron.ts` hardcodes `"mainnet"`.
- **Gross APY at or below target sets the fee to `minFeeBps`;** above target the formula result is clamped into `[minFeeBps, maxFeeBps]`. A missing or non-positive APY returns `skipped_no_data`. Every per-vault failure becomes `action: "error"` so one bad vault never aborts the cycle.
- **The APY math assumes single-asset vaults.** Only index 0 of the managed-funds array is read, live and historical. A multi-asset vault silently gets a wrong APY.
- **Gross APY adds locked fees back on both ends** of the window, so the measured APY is pre-fee. Annualization uses 365.2425 days, same as `src/backtest/`.
- **Windows under 10 minutes return `null`**, which surfaces as `skipped_no_data`, not as a noisy number.
- **The router simulation passes the vault address as `caller`.** That is what lets the Manager-gated `report` be read in simulation without a signature. Don't replace it with the helper account.
- **Vault discovery depends on the `role_type = 'manager'` filter** in `getManagedVaultsWithApy` (latest role change per vault via `DISTINCT ON`). Without it, fee-receiver or emergency-manager rotations pull in vaults the proxy doesn't control.
- **The indexer pool needs its `error` listener.** Without it, an idle-client error from a DB restart is an uncaught exception that kills the process mid-cycle.
- **Indexer TLS doesn't verify the certificate** (`rejectUnauthorized: false`, unless SSL is disabled via `INDEXER_DATABASE_SSL`). Deliberate: it matches the DeFindex API's connection.
- **No module-level side effects.** The RPC server and pg pool are built lazily so the pure math imports and tests with no env set. `src/helpers/stellar.ts` is the counter-example; don't copy it.
- **`signAndSubmit` never throws;** it returns `{ success: false, errorMessage }`. `src/helpers/stellar.ts`'s `sendAndConfirm` does throw.
- **The fee manager secret stays in process memory for the process lifetime.** Never log it; rotate via FeeProxy `set_fee_manager` when the host changes.

## Contracts with other modules

- **FeeProxy:** reads `get_vault_config`, writes `lock_fees` (see [fee-proxy.md](fee-proxy.md)). Changes to `VaultConfig` or `lock_fees` break the bot.
- **DeFindex vaults:** reads `fetch_total_managed_funds`, `total_supply`, `report` through the DeFindex router's `exec`. The router addresses are copied from `defindex-api`; keep them in sync.
- **DeFindex indexer Postgres (read-only):** the `parsed.*` views and tables in `indexer-db.ts`. A schema change in the indexer breaks discovery and the start snapshot.
- **`INDEXER_DATABASE_URL` is not `DATABASE_URL`.** The latter is the poller's own database (see [shared.md](shared.md)).

## Testing

- `pnpm test:stabilizer` runs the `node:test` suite over the pure math (`calculateRequiredFee`, `shouldAdjust`, `applyRateLimit`). No env, DB or network needed.
- Everything with I/O is untested and there is no mocking harness, so put new control logic in pure functions in `fee-stabilizer.ts`.
- Don't gate on `tsc --noEmit`; the repo runs through `tsx` and the Stellar SDK's declarations don't always resolve cleanly.
