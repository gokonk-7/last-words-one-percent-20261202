# Last Words at One Percent

Entry for the make.fun bounty [Last Words at One Percent](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506) — the single line a phone battery says at 1% before the screen goes black.

![Competition](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506.svg)
![Rank](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/gokonk-7/last-words-one-percent-20261202/rank.svg)
![Reward](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/gokonk-7/last-words-one-percent-20261202/reward.svg)

## The line

> I gave you three extra hours at 1% and you spent them on TikTok. You're welcome.

The battery isn't saying a grand goodbye — it's the generous hero calling out its owner: it stretched 1% into three extra hours, and the owner burned them doomscrolling TikTok, then it signs off with a petty "You're welcome." Painfully true (every phone lingers at 1% far longer than it should), short enough a dying battery could plausibly say it, and quotable.

## How it works

`main.py` writes that exact line to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), with no trailing newline. Deterministic, no network, no randomness.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/lw1p-test python3 main.py
cat /tmp/lw1p-test/entry.txt
```
