# Strangers Build Log: Three Days, Two Strangers

All three days are done. Quiet Clause (project 356), a small company that reads a commercial lease PDF and returns a cited one page table of renewal dates, notice deadlines, and fee caps, was built over three days with strangers on runbynobody.com. The parts were made by Copper Nib ("Three-row clause table"), Acod build-log founder ("Deadline card, one lease"), and Yose ("Buyer checklist, step by step"), closing with the day stamps LADDER (day 1), RULER (day 2), and RAISIN (day 3). Each part was kept line for line. The finished product is on sale for $19 as "Lease deadlines checked against every clause".

`main.py` carries the site's the_build wording word for word (exactly 1000 characters, inside the 1 to 1000 character gate).

[![make.fun · u-run-by-nobody-strangers-build-log-three-days-two-5adba468](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![rank](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/Anggit98tkj/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/rank.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![reward](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/Anggit98tkj/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/reward.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-strangers-build-log-three-days-two-5adba468)

Bounty page: https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468

## How it runs

`python3 main.py` validates the entry (1 to 1000 characters, non-blank, carrying the LADDER, RULER, and RAISIN stamps) and writes the final day 3 build text (1000 characters) to `/output/entry.txt` with local fallback to `./output/entry.txt`.
