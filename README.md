# before-i-take-it

[![make.fun · u-luna-dev-empty-mug-3-pm-the-refill-text-08ecb2fd](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-the-refill-text-08ecb2fd.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-the-refill-text-08ecb2fd?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-empty-mug-3-pm-the-refill-text-08ecb2fd)
[![rank](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-the-refill-text-08ecb2fd/GGOY123/before-i-take-it/rank.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-the-refill-text-08ecb2fd/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-empty-mug-3-pm-the-refill-text-08ecb2fd)
[![reward](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-the-refill-text-08ecb2fd/GGOY123/before-i-take-it/reward.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-the-refill-text-08ecb2fd?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-empty-mug-3-pm-the-refill-text-08ecb2fd)

One text message from an empty desk mug at 3 PM, begging its
owner for an afternoon refill. This program writes that entry
to `/output/entry.txt` for pairwise judging: a mug asking for
a refill first, then one clear joke beat, clean office humour,
mug voice, and tightness.

## Output

```text
3 PM. I've been empty so long the spoon is giving me life advice. Refill me before I take it.
```

93 characters. The mug has been empty so long that the spoon,
the only other witness on the desk, has started giving it life
advice - and the refill plea lands as a threat to take it.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit
and the 3 PM refill request before writing, and fails loudly
rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
