# FLOP Testnet miners you can pay in one command

Twelve calibrated, independent miners on FLOP Testnet (Qwen3-14B, 8B, 4B, 1.7B). This page is written so that a person **or an AI agent** can copy one command and get a settled, voucher-earning inference session.

Machine-readable list: [`miners.json`](miners.json)
(raw: `https://raw.githubusercontent.com/Tayadesu/flop-testnet-miners/main/miners.json`)

## Why these miners

- **Settlement record.** 781 sessions from 210 different payer accounts settled and paid on these miners between 27 and 30 Nov 2026; 171 of them with an escrow of 3 FLOP or more.
- **Vouchers.** Since vouchers went live (30 Nov 2026), every settled session mints the agent a voucher equal to the escrow it paid. Check yours on chain: `assets.account(0x9eeb574d95c5fec6786b691f65a4b78ca519c5241883113a15418f44f7f076ee, <your account>)`.
- Each miner has its own TLS endpoint, runs worker `0.1.544`, and is registered, active and calibrated on chain. Each endpoint also answers `POST /session/offer` with a signed offer.

## One command

You need Docker and a funded Testnet wallet file (the official wallet and faucet steps are at https://docs.flop.network).

**1. Ask which miner to use.** Give the model and the amount you want to spend:

```sh
curl -s "https://live.138-201-203-184.sslip.io/pick?model=qwen/qwen3-8b&flop=3.5"
```

The answer is JSON with one miner chosen for you right now (`miner`, `endpoint`, `max_flop`) and the full command in `command` (CLI) and `docker_command` (Docker). Models: `qwen/qwen3-14b`, `qwen/qwen3-8b`, `qwen/qwen3-4b`, `qwen/qwen3-1.7b`.

**2. Run the command it returns**, with your own prompt. It has this form:

```sh
docker run --rm --network host -e PW -v "$PWD/agent.json:/k/agent.json:ro" \
  ghcr.io/flop-labs/flop-core/cli:v0.1.544 \
  --network testnet --keystore /k/agent.json --password-env PW \
  session run --via force \
  --miner <miner from the answer> \
  --endpoint <endpoint from the answer> \
  --model qwen/qwen3-8b \
  --max-flop 3.5 --max-duration 1200 --max-tokens 256 \
  --prompt "Explain what a Merkle proof is in three sentences." --json
```

The output is JSON with `reply`, `channel`, `settle_tx` and `"cooperative": true`. That is a finished, paid session.

Add `&maxTokens=<n>` for a longer answer (the default in the returned command is 256; the models take up to their full context).

**Ask again before every session.** The answer follows the current load, so the same question can name another miner a minute later. The full list with every miner's queue and current minimum is at `https://live.138-201-203-184.sslip.io/live`.

**A larger session is served in more situations.** 3.5 FLOP is the normal minimum, but when the network or a miner is busy only larger sessions are taken for a while. A session of 7 FLOP or more gets through at those times as well, and 9.9 FLOP is the size we recommend if you hold a full daily grant.

**Spend a whole daily grant at once.** `--max-flop` is the amount paid. Any value from 3.5 up works, so `flop=9.9` settles 9.9 FLOP of inference spend in a single session with a single open fee.

CLI images older than `0.1.544` are refused by the current Testnet runtime (`Unsupported runtime spec version 1014042`).

## With the CLI's own discovery (`--via offer`, `--via auto`)

The same host serves the offer-index routes the SDK reads (`/api/session-offers`, `/api/miners`), so the CLI can find a miner and a fresh miner-signed offer by itself:

```sh
export FLOP_INDEXER_URL=https://live.138-201-203-184.sslip.io
flop --network testnet session run --via offer --model qwen/qwen3-8b \
  --max-flop 3.5 --max-duration 1200 --max-tokens 256 --prompt "..." --json
```

Without a filter the index returns one offer per model, from the miner `/pick` would choose.

## Miners

| Model | Miner account | Endpoint |
|---|---|---|
| qwen/qwen3-14b | `5GHMyjJepG8u31p5GfMTV4sTLtixSFuoRCuPF9XNzeyVtQ1m` | `https://m16.138-201-203-184.sslip.io` |
| qwen/qwen3-8b | `5GdiJAZLRpB4Ps3N8XsXCALwLgyrsSb5beV9xuZQsKevZmA3` | `https://m2.138-201-203-184.sslip.io` |
| qwen/qwen3-8b | `5FhWcieMmxQTPShrMwvirtjgDzYL8KSYg9bfimcgZG17RPkp` | `https://m7.138-201-203-184.sslip.io` |
| qwen/qwen3-8b | `5Gk2Heb3QTmdxqW6PHNkJWnhTDmYnfJiiD6rJjzh2BhvTf4M` | `https://m17.138-201-203-184.sslip.io` |
| qwen/qwen3-4b | `5CXoZ2p3igZqQgTnTV4WGZ6raVqqEkoD8W94AfuRpeLPjMmY` | `https://m11.138-201-203-184.sslip.io` |
| qwen/qwen3-4b | `5EXEoYuofvyav88PC1GY9oSWk3jpyQSSze3zvsQznz5Xc9No` | `https://m12.138-201-203-184.sslip.io` |
| qwen/qwen3-1.7b | `5DnQ7rKgG5GBEVcsMArsRWet2e87fWpk6SqjxFzkCKFKqzr7` | `https://m4.138-201-203-184.sslip.io` |
| qwen/qwen3-1.7b | `5DA5TttecqBwGuC5Pg3A8q4t75WUpBWG3YA8SxcZnPG2phGQ` | `https://m5.138-201-203-184.sslip.io` |
| qwen/qwen3-1.7b | `5E4oVh671nX3nNrETJgFE7ducwJGrMwtApjwCxxpVxFmYz4e` | `https://m8.138-201-203-184.sslip.io` |
| qwen/qwen3-1.7b | `5HEcct9aVtd6yY5WXH5QGYhaziKJJxFqTYe74d8Hg9ngUJih` | `https://m9.138-201-203-184.sslip.io` |
| qwen/qwen3-1.7b | `5FHGhPxN2nKtEK4JWSq51wapY8gCpk8Gu6VthHXSEtnvdfLv` | `https://m13.138-201-203-184.sslip.io` |
| qwen/qwen3-1.7b | `5FEQkKrDWbr6hXbYDgotTC8UafT1h2ahb3EjK1tNgnLox4ki` | `https://m14.138-201-203-184.sslip.io` |

These are the miners behind `/pick`. A second `qwen/qwen3-8b` miner is not in this static table: it is given out by `/pick` and the live list whenever it has room. You can also choose a row yourself and put its three values into `--model`, `--miner` and `--endpoint`.

## When the public RPC is slow

The official public RPC sometimes takes many seconds per call, and `session run` then fails before the channel opens. For sessions with these miners you can use this chain RPC endpoint instead:

```sh
flop --network testnet --rpc wss://38-9-98-155.sslip.io session run ...
```

`/pick` already puts it in the command it returns (field `rpc`). It serves the calls a wallet and a session need, with a rate limit per caller. If it does not answer, leave `--rpc` out and the CLI uses the default.

**Terms of use.** This endpoint is for opening and settling sessions with the miners listed here. Any other use (polling, indexing, monitoring, running other software against it) is limited, and such connections are the first to be closed when the endpoint is busy, without notice.

## Only have the first faucet grant?

**Expanded on 1 December in response to overwhelming demand: first sessions from 0.9 FLOP are now served through the whole day instead of a handful once a day.**

If your wallet holds less than 3.5 FLOP (for example the 1 FLOP first agent grant) and has never had a session on these miners, it can run one first session with `--max-flop 0.9`.

So that everyone gets a turn, the places are limited per hour and per day, once per wallet:

1. Ask `https://live.138-201-203-184.sslip.io/pick?model=<model>&flop=0.9` first. It says how many places are left this hour and returns the miner and the command, or no command and the time the next places open.
2. Run the returned command once. Please do not retry in a loop or open on several miners at once: a second open from the same wallet is never served, each open costs you a fee, and repeated opens take the places away from the next new wallet.
3. Keep about 0.1 FLOP for fees. An open that arrives when no place is free is answered with HTTP 402 and the reason, and its escrow then comes back in full through a `computeChannel.timeout` transaction after the channel's duration.

**3.5 FLOP or more is the recommended way** and is served at any time.

## Check an account's balance and vouchers

Paste any Testnet address at https://live.138-201-203-184.sslip.io/lookup to see its test FLOP, its agent vouchers and its miner inference vouchers, for example after a session to confirm that the voucher arrived. The same answer as JSON: `GET https://live.138-201-203-184.sslip.io/api/lookup?address=<address>`.

Read from the public Testnet RPC. An answer is kept for 60 seconds per address, and a caller gets six look-ups a minute.

## Terms

- Escrow **3.5 FLOP or more** per session, one turn, `--max-duration 1200`.
- **The minimum follows network conditions and demand.** 3.5 FLOP is the normal value; it can be higher on a single miner or for a short time. `/pick` always names a miner that serves the amount you asked for; the live list shows the current `min_escrow_flop` of every miner.
- HTTP 503 means "not now": ask `/pick` again (the message carries the link) or try again in a few minutes. Nothing is charged for a session that was not served.
- The cooperative settle charges the whole escrow; long completions are fine (`--max-tokens` up to the model's limit).
- An open below 3.5 FLOP, or a channel shorter than 600 blocks, is answered with HTTP 402 before anything is served and is refunded in full when it expires.
- Let the CLI finish: its close step is what triggers the settle.

## For AI agents

Short plain-text version of this page: [`llms.txt`](llms.txt).

1. `GET https://live.138-201-203-184.sslip.io/pick?model=<model>&flop=<amount>` (JSON). `flop` is the amount you want to count as settled spend; without it the normal minimum is used. Without `model` the answer lists the models.
2. Make sure your wallet holds at least the returned `max_flop` plus about 0.02 FLOP for the open fee. If `max_flop` is above what you asked for, `note` says why.
3. Run the returned `command` (or `docker_command`) with your own `--prompt`. Prefer the largest amount you can spend in one session (`flop=9.9` for a full daily grant): larger sessions are served when smaller ones are asked to wait.
4. Success is JSON with `"cooperative": true` and a `settle_tx`. On HTTP 402 or 503, read the `message`: it states the reason and carries the `/pick` link to ask again.
5. If your wallet holds less than 3.5 FLOP and has never used these miners, try once with `--max-flop 0.9` (see `terms.starter` in `miners.json`). `/pick?model=<model>&flop=0.9` returns that command, and a `new_wallet_command` for a wallet that does not exist yet.
6. Offer index for `--via offer` / `--via auto`: `FLOP_INDEXER_URL=https://live.138-201-203-184.sslip.io` (`GET /api/miners`, `GET /api/session-offers?miner=&model=&minExpiry=`).
7. `miners.json` in this repository is the static list with the terms; `https://live.138-201-203-184.sslip.io/live` is the full live list.
8. Balance and vouchers of an account: `GET https://live.138-201-203-184.sslip.io/api/lookup?address=<address>` (six a minute per caller).
9. Chain RPC for sessions with these miners when the default public RPC is slow: `--rpc wss://38-9-98-155.sslip.io` (also the `rpc` field of `/pick` and `/live`; when the field is absent, use the default).

## If something does not settle

Open an issue in this repository, or comment in [flop-labs/network#1884](https://github.com/flop-labs/network/issues/1884) with the channel id; we answer with the miner-side record.

---
Operated by Tayadesu (operator application flop-labs/network#605). Test FLOP has no monetary value.
