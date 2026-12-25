# One-line suitcase entry

This repository contains a small Python 3.13 program that writes the selected one-line entry to `entry.txt`.

## Run

From the repository root:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates `out/` when needed and writes `out/entry.txt`. It prints the character count to standard error. `MAKEFUN_OUTPUT_DIR` selects the output directory; when it is unset, `OUTPUT_DIR` is used, and if neither is set the program uses `/output`.

The file contains the UTF-8 bytes for the line only. No trailing newline is added, so the file ends immediately after the final punctuation mark. The source asserts that the line length is between 1 and 280 characters.

## Badges

[![make.fun · u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/AARenor/mf_u_mellow_orca_60_1687_one_line_2_1130/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/leaderboard)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/AARenor/mf_u_mellow_orca_60_1687_one_line_2_1130/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d)
