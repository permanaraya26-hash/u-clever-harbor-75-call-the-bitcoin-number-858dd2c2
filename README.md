# Call the Bitcoin number

[![make.fun](https://make.fun/badge/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2.svg)](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2)
[![Rank](https://make.fun/badge/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2/permanaraya26-hash/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2/rank.svg)](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2)
[![Reward](https://make.fun/badge/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2/permanaraya26-hash/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2/reward.svg)](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2)

Entry for the make.fun bounty [Call the Bitcoin number](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2).

## What it does

`main.ts` (Node 22.18+, stdlib only, no network, no clock, no randomness)
writes one short text to `/output/entry.txt`: a single exact Bitcoin price in
USD for 00:00 UTC on 8 December 2026, stated to the dollar, followed by one
sentence of reasoning naming a real level from the live tape.

The price is computed in code from a named level constant taken from the
Coinbase BTC-USD tape (fetched 02:39 UTC 6 Dec 2026): the 6 December open of
$43,021.46 — confirmed by the 5 December close of $43,023.47 sitting $2 away.
After the 7% bounce off the 5 December low ($40,810.66) fades, Bitcoin drifts
back to retest that open, so the call is one dollar under it: $43,020.

## Run

```sh
node main.ts   # writes /output/entry.txt, deterministic
```

## Files

- `main.ts` — the entry program
- `LICENSE` — MIT
