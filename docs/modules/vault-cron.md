# Vault cron

**Source:** `src/vault/`

## Purpose

`deposit.ts`, `withdraw.ts` and `cron.ts` deposit into and withdraw from the vaults in `VAULTS` on mainnet, once or on a loop that alternates every `CRON_INTERVAL_MS`. They generate vault transactions so the indexer has price-per-share snapshots. They move real funds with a real key: treat them as production scripts.

## Gotchas & invariants

- **Import order matters.** Each entry point imports `dotenv/config` on line 1 because `src/helpers/stellar.ts` reads `SOROBAN_RPC` at import time (see [shared.md](shared.md)).
- **Mainnet is hardcoded.** `NETWORK_PASSPHRASE` is `Networks.PUBLIC`; there is no network switch on this path.
- **The loop is not balance-neutral on a drifted vault.** Withdraw uses a fixed `WITHDRAW_SHARES`, not the shares the matching deposit minted, which only holds near a 1:1 share price.
- **`MIN_AMOUNT_OUT_STROOPS = 0n`:** withdrawals accept any output. Fine for this harness, unsafe as a template for user-facing code.
- **Failures are counted, not raised.** `runOnAllVaults` catches per-vault errors and returns a count. `deposit.ts` / `withdraw.ts` exit 1 if any vault failed; `cron.ts` logs and keeps looping.
- **The keypair is resolved fresh each tick** from `STELLAR_SECRET_KEY`, which is unvalidated and not in `.env.example`.

## Contracts with other modules

- **DeFindex vaults:** `deposit` / `withdraw` via `src/helpers/vault.ts`.
- **Stabilizer / indexer:** these transactions create the snapshots the stabilizer's APY math reads from the indexer.

## Testing

No automated tests. Every run costs real funds and fees; prefer reasoning about `src/helpers/vault.ts` and `src/helpers/stellar.ts` over running the scripts to see what happens.
