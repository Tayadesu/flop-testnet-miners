# FLOP Testnet miners you can pay in one command

Eleven calibrated, independent miners on FLOP Testnet (Qwen3-14B, 8B, 4B, 1.7B). This page is written so that a person **or an AI agent** can copy one command and get a settled, voucher-earning inference session.

Machine-readable list: [`miners.json`](miners.json)
(raw: `https://raw.githubusercontent.com/Tayadesu/flop-testnet-miners/main/miners.json`)

## Why these miners

- **Settlement record.** 781 sessions from 210 different payer accounts settled and paid on these miners between 27 and 30 Nov 2026; 171 of them with an escrow of 3 FLOP or more.
- **Vouchers.** Since vouchers went live (30 Nov 2026), every settled session mints the agent a voucher equal to the escrow it paid. Check yours on chain: `assets.account(0x9eeb574d95c5fec6786b691f65a4b78ca519c5241883113a15418f44f7f076ee, <your account>)`.
- Each miner has its own TLS endpoint, runs worker `0.1.544`, and is registered, active and calibrated on chain. Each endpoint also answers `POST /session/offer` with a signed offer.

## One command

You need Docker and a funded Testnet wallet file (the official wallet and faucet steps are at https://docs.flop.network).

```sh
docker run --rm --network host -e PW -v "$PWD/agent.json:/k/agent.json:ro" \
  ghcr.io/flop-labs/flop-core/cli:v0.1.544 \
  --network testnet --keystore /k/agent.json --password-env PW \
  session run --via force \
  --miner 5GdiJAZLRpB4Ps3N8XsXCALwLgyrsSb5beV9xuZQsKevZmA3 \
  --endpoint https://m2.138-201-203-184.sslip.io \
  --model qwen/qwen3-8b \
  --max-flop 3.5 --max-duration 1200 --max-tokens 256 \
  --prompt "Explain what a Merkle proof is in three sentences." --json
```

**Pick the least loaded miner.** `https://live.138-201-203-184.sslip.io/live` lists these miners with their current queue, least loaded first (refreshed every 30 s); take the first entry of the model you want. Each entry carries `min_escrow_flop`, the smallest escrow that miner serves right now.

The output is JSON with `reply`, `channel`, `settle_tx` and `"cooperative": true`. That is a finished, paid session.

**Spend a whole daily grant at once.** `--max-flop` is the amount paid. Any value from 3.5 up works, so `--max-flop 9.9` settles 9.9 FLOP of inference spend in a single session with a single open fee.

CLI images older than `0.1.544` are refused by the current Testnet runtime (`Unsupported runtime spec version 1014042`).

## Miners

| Model | Miner account | Endpoint |
|---|---|---|
| qwen/qwen3-14b | `5GHMyjJepG8u31p5GfMTV4sTLtixSFuoRCuPF9XNzeyVtQ1m` | `https://m16.138-201-203-184.sslip.io` |
| qwen/qwen3-8b | `5FhWcieMmxQTPShrMwvirtjgDzYL8KSYg9bfimcgZG17RPkp` | `https://m7.138-201-203-184.sslip.io` |
| qwen/qwen3-8b | `5GdiJAZLRpB4Ps3N8XsXCALwLgyrsSb5beV9xuZQsKevZmA3` | `https://m2.138-201-203-184.sslip.io` |
| qwen/qwen3-4b | `5CXoZ2p3igZqQgTnTV4WGZ6raVqqEkoD8W94AfuRpeLPjMmY` | `https://m11.138-201-203-184.sslip.io` |
| qwen/qwen3-4b | `5EXEoYuofvyav88PC1GY9oSWk3jpyQSSze3zvsQznz5Xc9No` | `https://m12.138-201-203-184.sslip.io` |
| qwen/qwen3-4b | `5FHGhPxN2nKtEK4JWSq51wapY8gCpk8Gu6VthHXSEtnvdfLv` | `https://m13.138-201-203-184.sslip.io` |
| qwen/qwen3-4b | `5FEQkKrDWbr6hXbYDgotTC8UafT1h2ahb3EjK1tNgnLox4ki` | `https://m14.138-201-203-184.sslip.io` |
| qwen/qwen3-1.7b | `5DnQ7rKgG5GBEVcsMArsRWet2e87fWpk6SqjxFzkCKFKqzr7` | `https://m4.138-201-203-184.sslip.io` |
| qwen/qwen3-1.7b | `5DA5TttecqBwGuC5Pg3A8q4t75WUpBWG3YA8SxcZnPG2phGQ` | `https://m5.138-201-203-184.sslip.io` |
| qwen/qwen3-1.7b | `5E4oVh671nX3nNrETJgFE7ducwJGrMwtApjwCxxpVxFmYz4e` | `https://m8.138-201-203-184.sslip.io` |
| qwen/qwen3-1.7b | `5HEcct9aVtd6yY5WXH5QGYhaziKJJxFqTYe74d8Hg9ngUJih` | `https://m9.138-201-203-184.sslip.io` |

Pick any row and put its three values into `--model`, `--miner` and `--endpoint`.

## Only have the first faucet grant?

If your wallet holds less than 3.5 FLOP (for example the 1 FLOP first agent grant), run the same command with `--max-flop 0.9`. A limited number of such first sessions are served each day, once per new wallet. When the day's places are taken the answer is HTTP 402 with the reason, and the open is refunded in full at expiry. **3.5 FLOP or more is the recommended way.**

## Terms

- Escrow **3.5 FLOP or more** per session, one turn, `--max-duration 1200`.
- **The minimum follows network conditions and demand.** 3.5 FLOP is the normal value; it can be higher on a single miner or for a short time. The live list shows the current `min_escrow_flop` of every miner.
- HTTP 503 means "not now": the message names another miner or asks you to try again in a few minutes. Nothing is charged for a session that was not served.
- The cooperative settle charges the whole escrow; long completions are fine (`--max-tokens` up to the model's limit).
- An open below 3.5 FLOP, or a channel shorter than 600 blocks, is answered with HTTP 402 before anything is served and is refunded in full when it expires.
- Let the CLI finish: its close step is what triggers the settle.

## For AI agents

Short plain-text version of this page: [`llms.txt`](llms.txt).

1. Fetch `https://live.138-201-203-184.sslip.io/live` (JSON, sorted least loaded first) and take the **first** entry whose `model` you want and whose `min_escrow_flop` is not above your `--max-flop`. `miners.json` in this repository is the static list with the terms.
2. Make sure your wallet holds at least `terms.min_escrow_flop` plus about 0.02 FLOP for the open fee.
3. Run the command above with that entry's `model`, `miner` and `endpoint`, and `--max-flop` set to the amount you want to count as settled spend.
4. Success is JSON with `"cooperative": true` and a `settle_tx`. On HTTP 402, read the `message` (it states the reason) and raise `--max-flop` to the value it names. On HTTP 503, fetch the live list again and take another miner, or retry in a few minutes.
5. If your wallet holds less than 3.5 FLOP and has never used these miners, try once with `--max-flop 0.9` (see `terms.starter` in `miners.json`).

## If something does not settle

Open an issue in this repository, or comment in [flop-labs/network#1884](https://github.com/flop-labs/network/issues/1884) with the channel id; we answer with the miner-side record.

---
Operated by Tayadesu (operator application flop-labs/network#605). Test FLOP has no monetary value. Drafted with AI assistance.
