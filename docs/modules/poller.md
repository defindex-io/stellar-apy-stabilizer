# Poller

**Source:** `src/poller/`

## Purpose

A long-running process that fetches each vault in `APY_POLL_VAULTS` from the DeFindex API's `/vault/:id/apy` endpoint every hour and appends it to a local `apy_history` table. It builds a series for offline analysis; nothing in the fee-control path reads it.

## Gotchas & invariants

- **Its env vars are not in `.env.example` and are not validated.** `DEFINDEX_API_URL` and `DEFINDEX_API_KEY` are read with `as string`, so a missing value sends a request to `undefined/vault/...` instead of failing at startup. `DATABASE_URL` is likewise unchecked (see [shared.md](shared.md)).
- **Units differ from the stabilizer.** The API value is stored verbatim and logged with a `%` suffix, while `calculateLiveGrossApy` returns a decimal. Convert before comparing the two series.
- **The poller needs DDL rights.** `ensureApyHistoryTable` runs `CREATE TABLE IF NOT EXISTS` plus an index on every boot.
- **Its pool has no `error` listener and no SSL config,** unlike the stabilizer's. An idle-client error surfaces as an uncaught exception.
- **Polling scope is `APY_POLL_VAULTS`, not `VAULTS`.** The two lists are separate on purpose (see [shared.md](shared.md)).
- **The interval is a compile-time constant** (`APY_POLL_INTERVAL_MS`), not env-driven.
- **One vault's failure doesn't stop the tick.** `recordOneVault` catches and logs; a non-2xx or a body without a numeric `apy` is a failure.

## Contracts with other modules

- **DeFindex API:** `GET {DEFINDEX_API_URL}/vault/:id/apy?network=…` with a bearer key. A response shape change breaks the `typeof body.apy === "number"` check.
- **Its own Postgres** via `DATABASE_URL`, not the indexer DB the stabilizer reads.

## Testing

No automated tests. Run `pnpm apy-poller` and check the per-vault log lines and the rows in `apy_history`.
