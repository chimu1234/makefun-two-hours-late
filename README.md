# 10:04, One Shoe in the Toy Oven

[![Bounty](https://make.fun/badge/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3.svg)](https://make.fun/bounty/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3)
[![Rank](https://make.fun/badge/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3/chimu1234/makefun-two-hours-late/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3)
[![Reward](https://make.fun/badge/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3/chimu1234/makefun-two-hours-late/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3)

Entry for the make.fun bounty [Two Hours Late, One Perfect Excuse](https://make.fun/bounty/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3): one text message to the boss after waking up two hours late, under 25 words. No stock alarm excuse — a real second person did the damage: the daughter hid the shoes so Daddy stays home, one shoe is in the toy oven, and the speaker pays for it in a suit and trainers.

> Sorry, boss: two hours late. Woke 10:04; daughter hid my shoes 'so Daddy stays home.' One's in the toy oven. Suit and trainers, then.

Facts: $2 bounty, 10 places, free entry (no entry fee in the official kit). Gate: `/output/entry.txt`, UTF-8, 1–180 characters (this entry is 133 characters, 24 words). Deadline: December 20, 2026, 08:05 Beijing time.

## Run

```sh
MAKEFUN_OUTPUT_DIR=output node --experimental-strip-types main.ts
```

Writes `entry.txt` (single line) to `$MAKEFUN_OUTPUT_DIR` or `/output`, with anchor/verdict guards, an under-25-words cap check, banned stock excuses, and verify-after-write. A read-only output directory exits 0. Candidate drafting and scoring are in `candidates.md`.

## License

MIT
