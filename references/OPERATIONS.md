# Complete Operations Reference

## Trading Operations

### `pumpfun buy <mint> <amount>`
Spend exactly `amount` of the coin's quote asset (SOL for most coins). Routes to where the coin trades: a pump.fun curve or PumpSwap, a Raydium LaunchLab curve or Raydium CPMM (`venue` in the result). A non-SOL coin spends that asset, which the wallet must hold.

| Option | Type | Default | Description |
|---|---|---|---|
| `--slippage` | INTEGER | 15 | Slippage tolerance percent |
| `--force-amm` | FLAG | off | Skip the bonding curve, buy in the pool (PumpSwap, or CPMM for LaunchLab coins) |
| `--fast` | FLAG | off | Send without waiting for the outcome; the result has `confirmed: false` |
| `--dry-run` | FLAG | off | Simulate trade without sending transaction |

### `pumpfun sell <mint> <amount>`
Sell tokens for the coin's quote asset, routed like `buy`. Amount can be a number or `all`. A pump.fun curve sell its reserves can't fully pay for sells what they cover and reports the rest as `tokens_kept`. A sell that empties the token account closes it in the same transaction and reports `token_account_closed` and `rent_recovered_sol`; a partial sell leaves it open.

| Option | Type | Default | Description |
|---|---|---|---|
| `--slippage` | INTEGER | 15 | Slippage tolerance percent |
| `--force-amm` | FLAG | off | Skip the bonding curve, sell in the pool (PumpSwap, or CPMM for LaunchLab coins) |
| `--fast` | FLAG | off | Send without waiting for the outcome; the result has `confirmed: false` |
| `--dry-run` | FLAG | off | Simulate trade without sending transaction |

### `pumpfun info <mint>`
Display on-chain token info — venue, quote asset, price, bonding progress, reserves and graduation status. pump.fun coins add creator fee and mayhem/cashback/holder-reward flags; LaunchLab coins add the launchpad (`platform`), curve fee, transfer fee and, once graduated, their CPMM pool.

| Option | Type | Default | Description |
|---|---|---|---|
| `--timeout` | FLOAT | 30.0 | RPC timeout in seconds |

## Token Launch

### `pumpfun launch`
Launch a new token on pump.fun (create_v2 + extend_account). With `--buy`, the opening buy goes in the same transaction.

| Option | Type | Required | Description |
|---|---|---|---|
| `--name` | TEXT | Yes | Token name |
| `--ticker` | TEXT | Yes | Token ticker/symbol |
| `--uri` | TEXT | Yes | Hosted metadata JSON; pump.fun no longer accepts anonymous uploads |
| `--buy` | FLOAT | No | Opening buy, in the quote asset |
| `--quote-mint` | TEXT | No | Price the coin in this mint instead of SOL; the wallet must hold it to buy |
| `--creator-fee-bps` | INTEGER | No | Creator fee; only applies to a coin priced in a QuoteControl mint (default: pump.fun's current minimum) |
| `--holder-reward` | FLAG | No | Pay the creator fee to holders instead of the creator |
| `--mayhem` | FLAG | No | Enable mayhem mode (SOL coins only) |
| `--slippage` | INTEGER | No | Slippage for the opening buy (default 15) |
| `--fast` | FLAG | No | Send without waiting for the outcome; the result has `confirmed: false` |

## Migration

### `pumpfun migrate <mint>`
Trigger migration of a pump.fun coin from bonding curve to PumpSwap AMM. Only works when bonding curve is complete. LaunchLab coins are migrated by Raydium, not by this command.

| Option | Type | Default | Description |
|---|---|---|---|
| `--fast` | FLAG | off | Send without waiting for the outcome; the result has `confirmed: false` |

## Rewards & Fees

### `pumpfun claim-cashback`
Claim volume-based cashback rewards in one quote asset.

| Option | Type | Default | Description |
|---|---|---|---|
| `--quote-mint` | TEXT | SOL | Quote asset the cashback accrued in |
| `--fast` | FLAG | off | Send without waiting for the outcome; the result has `confirmed: false` |

### `pumpfun close-volume-acc`
Close volume accumulator account and recover rent SOL.

| Option | Type | Default | Description |
|---|---|---|---|
| `--fast` | FLAG | off | Send without waiting for the outcome; the result has `confirmed: false` |

### `pumpfun collect-creator-fee`
Collect creator fees from pump.fun and PumpSwap vaults. Vaults are per quote asset, so fees earned in USDC need a separate run.

pump.fun's newer trades leave the creator fee on the coin's curve or pool until it is swept into the vault, so the command first sweeps every coin holding fees, found with `getProgramAccounts`: the eight largest in the collect transaction, the rest in transactions sent and confirmed before it. JSON output adds `coins_swept`, and `sweep_warning` when the RPC refused the search and only the vaults were collected, when some coins couldn't be swept (their fees still wait on them), or when a sweep's outcome is unknown (the collect takes what the vaults held when the CLI read them; if that sweep lands after the read, check it with `pumpfun tx-status`, and once it has landed its fees wait in the vault for the next collect).

| Option | Type | Default | Description |
|---|---|---|---|
| `--quote-mint` | TEXT | SOL | Quote asset to collect |
| `--fast` | FLAG | off | Send without waiting for the outcome; the result has `confirmed: false` |

## Transaction Status

### `pumpfun tx-status <signature>`
Check transaction confirmation status, slot, fee, and errors.

- `signature`: transaction signature in base58

## Wallet Management

### `pumpfun wallet create`
Generate a new wallet keypair and encrypt it.

| Option | Type | Description |
|---|---|---|
| `--force` | FLAG | Overwrite existing wallet file |
| `--password` | TEXT | Wallet password (or set `PUMPFUN_PASSWORD` env var) |

### `pumpfun wallet import <keypair_json>`
Import an existing Solana keypair JSON file and encrypt it.

| Option | Type | Description |
|---|---|---|
| `--force` | FLAG | Overwrite existing wallet file |
| `--password` | TEXT | Wallet password (or set `PUMPFUN_PASSWORD` env var) |

### `pumpfun wallet show`
Display wallet public key (no password needed).

### `pumpfun wallet export`
Export wallet as standard Solana keypair JSON (unencrypted).

| Option | Type | Required | Description |
|---|---|---|---|
| `--output` | TEXT | Yes | Output path for Solana keypair JSON |

### `pumpfun wallet balance`
Check SOL balance (no password needed).

### `pumpfun wallet tokens`
List all token accounts with balances (no password needed).

| Option | Type | Description |
|---|---|---|
| `--show-empty` | FLAG | Include zero-balance token accounts |

### `pumpfun wallet transfer <recipient> <amount>`
Transfer SOL or tokens to another wallet. Amount can be a number or `all`.

| Option | Type | Description |
|---|---|---|
| `--mint` | TEXT | Token mint address (omit for SOL transfer) |
| `--fast` | FLAG | Send without waiting for the outcome; the result has `confirmed: false` |

### `pumpfun wallet close-atas`
Close all empty token accounts, 20 per transaction (`signatures` lists them all), and recover their rent: `recovered_sol` is what the closed accounts held. Accounts the wallet can't close (frozen, or another wallet holds the close authority) are listed in `skipped` and left as they are. If the RPC can't list the wallet's accounts, it fails with an error rather than reporting nothing to close. If a later batch fails, the result still reports what closed, with the failure in `incomplete`; when it says a batch's outcome is unknown, up to that batch's accounts may have closed after all. With `--fast`, `closed`, `signatures` and `recovered_sol` count batches as sent, so one that then fails on chain is missing from `incomplete`.

| Option | Type | Description |
|---|---|---|
| `--fast` | FLAG | Send without waiting for the outcome; the result has `confirmed: false` |

### `pumpfun wallet drain <recipient>`
Close empty ATAs, then transfer all remaining SOL to recipient.

- `ata_skipped` lists empty accounts the wallet can't close (frozen, or another wallet's close authority).
- It closes every empty account it can and waits for those closes to land before sending the SOL, so their rent goes with it.
- If the close step fails (a failed transaction, or the RPC couldn't list the accounts), `ata_error` says why and the SOL transfer is still attempted. If only a later batch failed, `ata_incomplete` says how many weren't confirmed closed; when its outcome is unknown, they may have closed after all.
- The transfer's own result is `sol_signature`, or `sol_error` if it failed.
- It always waits for each transaction's outcome; it has no `--fast`.

## Token Discovery

Listings come from pump.fun's frontend API and contain pump.fun coins only. Each
row names its quote asset (`quote_symbol`) and USD market cap. With an RPC set,
rows also carry `price` (in the quote asset) and `bonding_progress` read from
chain; without one those fields are absent, so check `pumpfun info <mint>` before
trading.

### `pumpfun tokens trending [--limit N]`
Coins moving most right now (pump.fun's movers board).

| Option | Type | Default | Description |
|---|---|---|---|
| `--limit` / `-n` | INTEGER | 20 | Number of tokens to show |

### `pumpfun tokens new [--limit N]`
Recently launched tokens.

| Option | Type | Default | Description |
|---|---|---|---|
| `--limit` / `-n` | INTEGER | 20 | Number of tokens to show |

### `pumpfun tokens graduating [--limit N]`
Tokens closest to bonding curve completion, as pump.fun ranks them.

| Option | Type | Default | Description |
|---|---|---|---|
| `--limit` / `-n` | INTEGER | 20 | Number of tokens to show |

### `pumpfun tokens recommended [--limit N]`
Recommended tokens by pump.fun. pump.fun serves at most 10 across all chains, and the CLI keeps only the pump.fun coins, so expect fewer.

| Option | Type | Default | Description |
|---|---|---|---|
| `--limit` / `-n` | INTEGER | 10 | Number of tokens to show |

### `pumpfun tokens search <query> [--limit N]`
Search tokens by name or ticker, older coins included. A mint address finds that coin too; for its on-chain state use `pumpfun info <mint>`.

| Option | Type | Default | Description |
|---|---|---|---|
| `--limit` / `-n` | INTEGER | 20 | Number of tokens to show |

## Configuration

### `pumpfun config set <key> <value>`
Set a config value (e.g., `pumpfun config set rpc https://...`).

### `pumpfun config get <key>`
Get a config value.

### `pumpfun config list`
List all config values.

### `pumpfun config delete <key>`
Delete a config value.

## Global Options (apply to all commands)

| Option | Type | Description |
|---|---|---|
| `--json` | FLAG | Output as JSON |
| `--rpc` | TEXT | Solana RPC endpoint URL |
| `--keyfile` | TEXT | Path to encrypted wallet keystore |
| `--priority-fee` | INTEGER | Priority fee in micro-lamports |
| `--compute-units` | INTEGER | Compute unit limit |
