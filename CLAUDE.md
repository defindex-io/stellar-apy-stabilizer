# stellar-apy-stabilizer

Two Soroban contracts, live on mainnet. `FeeProxy` holds the Manager role of DeFindex vaults, so an operator key can
move the performance fee inside each vault's limits. `BoostTreasury` holds the budgets that top up vault yield, and
those are real tokens. The TypeScript side is a fee bot, an APY poller and a deposit/withdraw cron.

This repo is public.

**Live fees and boosts are run by `defindex-api` (`src/vault-ops/`), not by the bot here.** The bot in
`src/stabilizer/` is an older copy of that logic. Fix fee behavior in the API. Never run both live: they would
sign with the same fee manager key and fight over the same vaults.

## Commands

There is no CI: run the tests before pushing.

- `cargo test`: both contracts, no prior build needed. One file (`contracts/fee-proxy/src/test.rs`):
  `cargo test -p fee-proxy`. One test: `cargo test -p fee-proxy test_integration_lock_fees`
- `stellar contract build`: builds both contracts to WASM.
- `pnpm install`, then `pnpm test:stabilizer`: the bot's math, offline. Nothing else in TypeScript has tests.
- `cargo fmt --check` fails on `main`. Don't reformat files you are not changing.

## Commands that send mainnet transactions

Never run these to try something out. The network is hardcoded to mainnet in all the TypeScript ones.

- `pnpm deposit`, `pnpm withdraw`, `pnpm cron`: move real funds at once, with no dry run and no prompt.
- `pnpm stabilizer`: signs `lock_fees` only when `VAULT_OPS_DRY_RUN` is exactly `false`. Any other value, or none,
  is a dry run, which still logs `adjusted`, with `tx=DRY_RUN`.
- `src/fee-proxy/bash/*.sh` and `src/boost-treasury/bash/*.sh`: send after a y/N prompt. All default to mainnet
  except `fee-proxy/bash/deploy.sh`, which defaults to testnet.
- Safe: `src/bash/invoke-xdr.sh` and `boost-treasury/bash/deposit-xdr.sh` only print an unsigned transaction.

## Two FeeProxy addresses

`mainnet.contracts.json` has the current one, and the bash scripts read it. `src/stabilizer/constants.ts` (the bot's
default), `monitor.sql` and `.env.example` still have the previous one, from `old.mainnet.contracts.bck.json`. With
the default, the bot sees only vaults still managed by the old proxy and logs no error about the rest. Before
trusting either, set `FEE_PROXY_ADDRESS_MAINNET` for the bot and replace the address in the query.

## Deploy

By hand, with the two `deploy.sh` scripts; merging deploys nothing.

- Neither contract can be upgraded. A source change reaches mainnet only as a new deployment, and every vault or
  campaign must then be moved to it.
- `deploy.sh` reuses any WASM already in `target/`, even an old one. Run `stellar contract build` first.
- It doesn't record the new address. Update `mainnet.contracts.json` here and `src/vault-ops/vault-ops.constants.ts`
  in `defindex-api`, which also copies the function names and error codes: never renumber an error.

## Other repos

- FeeProxy calls the vault's Manager functions by name. A rename in `stellar-contracts` compiles here and fails at
  runtime; only the integration tests, which run the WASM in `external-contracts/`, can catch it.
- The bot and `monitor.sql` read `parsed.*` tables and views that `stellar-indexer` owns.
- The DeFindex router address in `src/stabilizer/constants.ts` is copied from `defindex-api`.

The README's function lists are out of date (`register_vault`, `register_campaign`, `reallocate`, `rescue_orphan`):
read the contract source.

## Module docs

`docs/modules/README.md` routes each source path to one doc. Read only the doc of the module you change.
They hold what the code can't tell you: quirks, invariants, contracts with other modules. When your
change alters one of those, rewrite that line in the same change. No file maps, changelogs or dates,
150 lines max per doc, and never business or private information (partner terms, prices, people, deals).
