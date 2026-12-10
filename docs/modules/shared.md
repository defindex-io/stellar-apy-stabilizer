# Shared helpers

**Source:** `src/helpers/`, `src/constants/`

## Purpose

The shared layer under the Node entry points: `log`/`sleep`, the poller's Postgres pool, Stellar tx plumbing and vault `deposit`/`withdraw` calls for the vault cron, and the vault lists and tuning constants. `log.ts` is imported by every entry point, the stabilizer included.

## Gotchas & invariants

- **`helpers/stellar.ts` builds `rpcServer` at import time** from `SOROBAN_RPC`. Anything importing it, even transitively, must load `dotenv/config` first or gets a server on `undefined`; that is why each entry point imports `dotenv/config` on its first line. New code should use the lazy shape of `src/stabilizer/stellar-rpc.ts`.
- **`DATABASE_URL`, `SOROBAN_RPC` and `STELLAR_SECRET_KEY` are unvalidated** (`as string`) and absent from `.env.example`. Failures show up as confusing runtime errors.
- **Two unrelated databases.** `DATABASE_URL` is the poller's own store; `INDEXER_DATABASE_URL` (stabilizer) is the read-only DeFindex indexer. Never point them at the same place.
- **`helpers/db.ts`'s pool has no SSL block and no `error` listener,** both of which the stabilizer's pool has to survive managed Postgres. Port them before running this against a managed provider.
- **Constants are duplicated with the stabilizer and can drift.** `NETWORK_PASSPHRASE` here is a single mainnet value (no network switch); the stabilizer has a per-network record. `TX_FEE`, `TX_TIMEOUT_SECONDS`, `POLL_INTERVAL_MS`, `POLL_TIMEOUT_MS` exist in both with the same values; changing one doesn't change the other.
- **`VAULTS` and `APY_POLL_VAULTS` are separate lists on purpose** and don't overlap, so polling scope and the cron's fund-moving scope change independently. Only `VAULT_NAMES` spans both.
- **`sendAndConfirm` throws; the stabilizer's `signAndSubmit` doesn't.** Callers here must wrap it, which is why `runOnAllVaults` has its own try/catch.
- **Deposit is in token units, withdraw in shares.** `DEPOSIT_AMOUNT_STROOPS` and `WITHDRAW_SHARES` only match while a vault's share price is near 1:1 (see [vault-cron.md](vault-cron.md)).

## Contracts with other modules

- Consumed by [poller.md](poller.md) (`log`, `db`, constants), [vault-cron.md](vault-cron.md) (all of it) and [stabilizer.md](stabilizer.md) (`log` only).
- **DeFindex vault:** `depositToVault` / `withdrawFromVault` build `deposit(amounts_desired, amounts_min, from, invest)` and `withdraw(withdraw_shares, min_amounts_out, from)` by symbol. A vault signature change only shows up as a failing simulation.

## Testing

No automated tests. The vault calls are exercised only by running the vault cron on mainnet.
