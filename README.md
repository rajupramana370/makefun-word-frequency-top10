# Fastest Top-10 Word Frequency Sprint in Node

[![make.fun](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/rajupramana370/makefun-word-frequency-top10/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/rajupramana370/makefun-word-frequency-top10/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

A single-pass Node program that reads the one input file in `/input`, counts
lowercase a-z words with a `Map`, and writes the ten most frequent words
(count descending, word ascending on ties) to `/output`. The scan slices each
word run directly out of one latin1 read, and the top ten are kept with a
bounded insertion instead of sorting every distinct word, so allocation and
selection overhead stay small on multi-megabyte texts. Words are counted
whole at any length, counts are plain numbers, and `constructor` is an
ordinary word.

## Run it

```sh
mkdir -p /tmp/in /tmp/out
printf 'beta alpha beta gamma alpha beta\ndelta alpha\n' > /tmp/in/sample.in
MAKEFUN_INPUT_DIR=/tmp/in MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/sample.out
```

Expected output:

```text
alpha 3
beta 3
delta 1
gamma 1
```

Built for the [make.fun](https://make.fun/?ref=raju-pramana) bounty
[Fastest Top-10 Word Frequency Sprint in Node](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636).
