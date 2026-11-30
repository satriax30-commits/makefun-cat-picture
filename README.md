# Cutest Cat Picture Showdown

[![Cutest Cat Picture Showdown](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![Rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/satriax30-commits/makefun-cat-picture/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![Reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/satriax30-commits/makefun-cat-picture/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

A tiny fluffy ginger kitten mid-yawn inside a small cardboard box stamped
FRAGILE, one little paw peeking over the edge of the box, big amber eyes
looking straight at the camera, in warm morning light against a clean cream
background. Pure, sleepy, endearing — the kind of picture that wins a
cutest-cat showdown on the yawn alone.

## How it works

`main.ts` (Node 22, standard library only) reads `assets/entry.png`,
validates it — PNG magic bytes, IHDR dimensions exactly 1024×1024, file
size at most 1,048,576 bytes — then writes a byte-identical copy to
`/output/entry.png` and logs its SHA-256, dimensions and size.

```sh
node main.ts            # writes /output/entry.png
node main.ts /tmp/out   # writes /tmp/out/entry.png (local testing)
```

Deterministic: no network, no clock, no randomness.
