# Ops scripts

**Source:** `src/bash/`, `src/fee-proxy/bash/`, `src/boost-treasury/bash/`

## Purpose

Interactive Bash wrappers around the Stellar CLI that deploy and operate both contracts. Each prompts for anything not passed positionally, checks the signer's XLM balance, prints a summary, and submits only after a `[y/N]` confirmation. `src/bash/invoke-xdr.sh` and `src/boost-treasury/bash/deposit-xdr.sh` build unsigned XDR instead, for offline multisig signing.

## Gotchas & invariants

- **Deploy scripts don't record the address.** Both print a `jq` one-liner to update `<network>.contracts.json` by hand. Skipping it leaves every other script, which resolves contracts from that file, pointed at the previous deployment. The stale default in `src/stabilizer/constants.ts` is what that looks like.
- **The constructors call `admin.require_auth()`,** so the admin must sign the deploy.
- **Only `mainnet.contracts.json` exists.** Testnet runs must pass literal `C...` addresses.
- **Unsigned XDR bakes in the source account's sequence number.** That account must not submit anything else before the signed envelope lands. Envelopes are valid for one hour (`TX_VALID_SECONDS=3600`).
- **`invoke-xdr.sh` only works when the authorized address is the transaction source.** Envelope signatures satisfy `require_auth()` for the source only, which covers admin-gated functions and `accept_admin`, not functions that authorize a third address.
- **`register_vault.sh` refuses `config.admin != signer` up front,** because the contract requires `config.admin`'s auth and also checks it is the vault's current Manager. To operate the proxy from another key, first hand the vault's Manager role to that key.
- **Inclusion fee is 0.1 XLM (`DEFAULT_INCLUSION_FEE=1000000` stroops), not the CLI default,** which fails with `txINSUFFICIENT_FEE` during fee surges. Override with `INCLUSION_FEE=<stroops>`.
- **Amounts are raw token units.** No script converts decimals.
- **The helper block is copy-pasted into all 14 scripts** (`die`, prompts, `resolve_with_default`, `resolve_required`, `run_with_spinner`, `ensure_network`, network constants). A fix in one is not a fix in the others; grep first.
- **`set -euo pipefail` everywhere.** That is why the arg resolvers use the `${1-__UNSET__}` sentinel; in a positional slot, `-` means "use the default".
- **`run_with_spinner` draws on stderr** so it is safe inside `$(...)`.

## Contracts with other modules

- Calls FeeProxy and BoostTreasury entrypoints by argument name (see [fee-proxy.md](fee-proxy.md), [boost-treasury.md](boost-treasury.md)). A renamed parameter breaks the matching script.
- Needs the Stellar CLI on `PATH` and `jq` for contract-name lookup; deploy scripts need Rust with the `wasm32v1-none` target to build a missing WASM.

## Testing

No automated tests. For a dry check, use `invoke-xdr.sh`: its `tx simulate` step verifies the call would succeed and it never submits.
