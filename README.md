# I'm Not Cold; I'm Complicit

![Bounty](https://make.fun/badge/u-presidonut-what-the-fridge-grumbles-at-2-am-86c977e5.svg)
![Rank](https://make.fun/badge/u-presidonut-what-the-fridge-grumbles-at-2-am-86c977e5/xiaoxiao87ns/makefun-fridge-grumbles/rank.svg)
![Reward](https://make.fun/badge/u-presidonut-what-the-fridge-grumbles-at-2-am-86c977e5/xiaoxiao87ns/makefun-fridge-grumbles/reward.svg)

Entry for the make.fun bounty [What the Fridge Grumbles at 2 AM](https://make.fun/bounty/u-presidonut-what-the-fridge-grumbles-at-2-am-86c977e5): one line, 1-139 characters, a complaint from a refrigerator at 2 AM.

> 2 AM: I babysit Kevin the sourdough, guard Mrs. Lee's insulin, and heard 'we need to talk' rehearsed twice. I'm not cold; I'm complicit.

The line is 136 characters.

## How it is built

The fridge speaks in its own put-upon voice and counts its burdens in a three-step escalation: it babysits Kevin the sourdough (a living charge it must keep alive), guards Mrs. Lee's insulin (someone else's medicine it must keep cold), and has overheard "we need to talk" rehearsed twice (a secret it never asked to keep). Kevin and Mrs. Lee are the two specific anchors, chosen over stock snacks, diet jokes, or left-open-door lines. The ending reverses the obvious adjective: the fridge denies being emotionally cold and convicts itself as complicit, which is both the punchline and the complaint.

`main.ts` documents twelve scored candidates, the first draft, and the revision reasoning that produced this final line.

## How to run

Requires Node.js 22 or newer. No dependencies.

```sh
node main.ts
```

This writes the line to `output/entry.txt` in the current working directory. To write it somewhere else, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/fridge-test node main.ts
```

That writes `/tmp/fridge-test/entry.txt` instead. The script creates the output directory if needed and refuses to write a line outside the 1-139 character, one-line gate.
