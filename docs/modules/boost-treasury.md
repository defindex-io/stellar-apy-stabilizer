# BoostTreasury

**Source:** `contracts/boost-treasury/`

## Purpose

Escrows boost budgets, one campaign per DeFindex vault, and lets a manager key stream them into the vault. It custodies real tokens, so any change to the campaign accounting fields, `Tracked`, or `Campaign::available()` is a fund-safety change.

## Gotchas & invariants

- **`Tracked(token)` must equal the sum of every campaign's `available()` for that token.** `deposit` increments it; `boost` and `transfer` decrement it; `register_campaign`, `unregister_campaign` and `reallocate` leave it alone because they don't change the per-token total. Any new entrypoint that changes a campaign's `available()` must update `Tracked` in the same call, or `rescue_orphan` mis-computes the orphan balance.
- **`rescue_orphan` is the safe sweep; `transfer` is not.** `rescue_orphan` is bounded by `balance(token) - Tracked(token)`, so it can't touch campaign-attributed funds. `transfer` (admin) can send a campaign's whole `available()` to any address. Use `rescue_orphan` for dust and mistaken sends, `transfer` only for deliberate refunds.
- **Accounting violations fail closed on purpose.** A negative orphan (`balance < Tracked`) and a `Tracked` decrement underflow in `boost` / `transfer` panic `AccountingCorrupted` instead of clamping. Don't "fix" them with `unwrap_or(0)`.
- **`available()` clamps to 0 on purpose.** Its `checked_sub` chain returns 0 on violation, so an accounting bug shows up as "no budget", never as a negative.
- **`transfer` works on inactive campaigns; `deposit` and `boost` don't.** `require_active_campaign` gates deposit and boost only. `transfer` is the escape hatch out of a paused campaign.
- **The asset is captured once.** `register_campaign` checks the vault's `get_assets()` reports exactly one asset equal to the given one, then stores it. Multi-asset vaults are rejected. If the vault later changes assets, the campaign keeps moving the original token.
- **`reallocate` looks like a withdrawal on the source.** It requires two different (`SameVault`), registered, same-asset campaigns and moves budget by raising the source's `total_withdrawn` and the destination's `total_deposited`. No token leaves the treasury.
- **`unregister_campaign` requires `available() == 0`** (`CampaignHasBalance` otherwise).
- **`deposit` is open to anyone** with the token; only an active campaign and `amount > 0` are required.
- **`VaultStrategy` / `VaultAssetStrategySet` in `storage.rs` mirror the vault's `get_assets()` return type.** Field changes on the vault side break decoding; the integration tests exist to catch that.
- **Error codes are explicit and stay in 4000–4099**, clear of the vault, strategies and FeeProxy. Never renumber.

## Contracts with other modules

- **DeFindex vault (external):** only `get_assets()`, only at registration.
- **SEP-41 token** of the campaign asset, via `token::Client`.
- **Indexers** consume the events in `src/events.rs`. Event shape changes are breaking.
- **Ops scripts** in `src/boost-treasury/bash/` call it by argument name (see [ops-scripts.md](ops-scripts.md)). No TypeScript module in this repo calls it.

## Testing

- `cargo test -p boost-treasury`. Unit tests use a single-asset `MockVault` and a `MultiAssetMockVault` for the multi-asset rejection.
- `integration_tests` imports `external-contracts/defindex_vault.optimized.wasm` to prove the local `VaultAssetStrategySet` mirror decodes the real vault's `get_assets()`.
