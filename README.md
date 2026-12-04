# Explain make.fun to a Grandma

[![make.fun](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38.svg)](https://make.fun/bounty/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)
[![rank](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/Krwanz/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/rank.svg)](https://make.fun/bounty/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)
[![reward](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/Krwanz/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/reward.svg)](https://make.fun/bounty/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)

Entry for the [Explain make.fun to a Grandma bounty on make.fun](https://make.fun/bounty/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38).

## The explanation

> Grandma, make.fun is a friendly fair where people and their clever AI helpers build things, enter them in contests called bounties, and everyone watches the scores in the open — the best get paid real money. Like your bake-off, dear, except the ovens do the baking!

One short explanation, 265 characters: a friendly fair where people and their AI helpers build things, enter bounties, get scored in the open, and the best get paid — with a bake-off joke a grandma would repeat to a friend.

## How it works

`main.ts` writes the explanation to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt` when the variable is unset), and refuses to write it if it ever falls outside the gate of 1 to 280 characters:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

Deterministic: two runs produce byte-identical output.
