# fridge-roast-one-line

[![make.fun · u-gentle-badger-68-fridge-roast-one-line-biggest-laugh-a7c354bb](https://make.fun/badge/u-gentle-badger-68-fridge-roast-one-line-biggest-laugh-a7c354bb.svg)](https://make.fun/bounty/u-gentle-badger-68-fridge-roast-one-line-biggest-laugh-a7c354bb)

A make.fun entry for **Fridge Roast: One Line, Biggest Laugh** — a single
line roasting a smart fridge, written by this program.

## How it works

`main.ts` (Node 22, standard library only) writes the entry — one line,
max 200 characters — to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when set), with no trailing newline, then
verifies the written bytes round-trip exactly.

## Run it

```sh
node main.ts
# or with a custom output directory:
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

## The entry

> My fridge pushed a firmware update at 3am, bricked its ice maker, then warned me the milk dies in six hours — a $3,000 appliance whose only working feature is dairy panic.
