# FeeProxy

**Source:** `contracts/fee-proxy/`

## Purpose

Takes over the Manager role of a DeFindex vault and re-exposes a narrow, auth-gated surface: a shared fee manager key can move the performance fee inside per-vault bounds, and the vault's registered `config.admin` keeps every other Manager power. It is the only thing between a shared bot key and full Manager rights on live vaults, so any change to the auth helpers or bounds validation is a security change.

## Gotchas & invariants

- **`register_vault` must keep its own current-Manager check.** `require_config_admin_is_vault_manager` reads `vault.get_manager()` and panics `VaultManagedByProxy` if the Manager is already the proxy, or `NotVaultManager` if it is not `config.admin`. Don't drop it in favour of the vault's own `set_manager` auth: when the Manager is already the proxy, the proxy's nested call is the direct invoker and satisfies that auth itself, so anyone could register the vault with themselves as `config.admin`.
- **A vault whose Manager was set to the proxy by hand, with no config, can't be registered.** Recover it through the vault's own role holders, not the proxy.
- **Registration is not idempotent.** A second `register_vault` for the same vault panics `VaultAlreadyRegistered`.
- **Auth failure is a panic before any signature is checked.** `require_fee_manager_or_vault_admin` loads the config, compares `caller` against the fee manager and `config.admin`, and only then calls `caller.require_auth()`. A caller matching neither panics `Unauthorized`.
- **`caller` on `lock_fees` / `distribute_fees` is a parameter, not the tx source.** It is the address whose auth is required; it doesn't have to be the outer transaction's signer.
- **`lock_fees(None)` skips bounds validation and emits no event.** Both the `[min_fee_bps, max_fee_bps]` check and `FeesLocked` sit inside `if let Some`. A `None` re-lock is invisible to an event-driven indexer.
- **`set_vault_manager` can evict the proxy.** If `new_manager` is not the proxy, the vault config is deleted and `VaultUnregistered` fires. If it is the proxy, the config survives and no event fires.
- **`target_apy_bps` is unbounded.** `validate_fee_bounds` only enforces `min_fee_bps <= max_fee_bps <= 10_000`; `register_vault` and `set_target_apy` accept any `u32` target.
- **Read-only getters don't bump instance TTL.** Only mutating entrypoints call `extend_instance_ttl`. `get_vault_config` does bump the vault's persistent entry (inside `storage::get_vault_config`). A proxy that is only read from would let its instance entry expire.
- **Error codes are explicit and fixed.** `ContractError` stays in 3000–3099 so it never collides with the vault (100–199), strategies (200–299) or BoostTreasury (4000–4099). `VaultManagedByProxy = 3012` and `NotVaultManager = 3013` sit at the end of the enum with explicit values; never renumber, indexers and clients match on codes.

## Contracts with other modules

- **DeFindex vault (external).** Called by symbol name through `call_vault` and `get_vault_manager`. A renamed or re-typed vault Manager function breaks the proxy at runtime, not at compile time; `integration_tests` against the vendored WASM is the only guard.
- **Stabilizer** reads `get_vault_config` and calls `lock_fees` (see [stabilizer.md](stabilizer.md)). Changing `VaultConfig` fields or the `lock_fees` signature breaks the bot.
- **Indexers** consume the events in `src/events.rs`. Event shape changes are breaking.
- **Ops scripts** in `src/fee-proxy/bash/` build calls by argument name (see [ops-scripts.md](ops-scripts.md)).

## Testing

- `cargo test -p fee-proxy`. Unit tests use `MockVault`, which implements only the Manager surface the proxy calls.
- `cargo test -p fee-proxy integration_tests` runs against the real vault bytecode via `contractimport!` of `external-contracts/defindex_vault.optimized.wasm`.
- Mock vaults must start with the registering admin as Manager, matching real registrations; otherwise the current-Manager check fails.
- In the real-vault `VaultManagedByProxy` test, the attacking `register_vault` call is authorized only as the stranger via `mock_auths`. Don't switch that step to `mock_all_auths`, or it no longer reproduces the takeover.
