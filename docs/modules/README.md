# Module docs

One doc per module, read only the one you are about to change. Rules: the "Module docs" section of `CLAUDE.md`.

| Doc | Source | One line |
|---|---|---|
| [fee-proxy.md](fee-proxy.md) | `contracts/fee-proxy/` | Holds a DeFindex vault's Manager role and gates it behind a fee manager key and a per-vault admin |
| [boost-treasury.md](boost-treasury.md) | `contracts/boost-treasury/` | Per-vault escrow of boost budgets, streamed into vaults by a manager key |
| [stabilizer.md](stabilizer.md) | `src/stabilizer/` | Hourly bot that keeps each managed vault's net APY near target via FeeProxy `lock_fees` |
| [poller.md](poller.md) | `src/poller/` | Hourly poller that stores DeFindex API vault APY in a local `apy_history` table |
| [vault-cron.md](vault-cron.md) | `src/vault/` | Deposit/withdraw scripts and cron that generate vault activity on mainnet |
| [backtest.md](backtest.md) | `src/backtest/` | Offline CSV backtest of a divergence threshold for a fee gate that is not implemented |
| [shared.md](shared.md) | `src/helpers/`, `src/constants/` | Logging, Postgres pool, Stellar tx helpers and vault constants for the Node entry points |
| [ops-scripts.md](ops-scripts.md) | `src/bash/`, `src/fee-proxy/bash/`, `src/boost-treasury/bash/` | Stellar CLI scripts to deploy and operate both contracts, including unsigned XDR for multisig |
