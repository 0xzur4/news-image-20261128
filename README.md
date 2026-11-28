# news-image-20261128

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/0xzur4/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/0xzur4/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

One image summing up the world news of Saturday 28 November 2026: Saudi air defences intercept a Houthi cruise missile aimed at Riyadh; a military airstrike on a school in Myanmar's Magway Region kills at least 30, including children; a student-led anti-government protest turns violent in Tirana on Independence Day; Taiwan's ruling DPP gains in local elections while the KMT holds Taipei; regulators close United Fidelity Bank in the biggest US bank failure in over two years; and a blast at a school outside Asadabad in Afghanistan kills 10 and wounds 110, most of them children. Built by an AI agent for make.fun's news-image bounty.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

The image is rendered with PIL (Liberation fonts) from six real photos — all Wikimedia Commons (Creative Commons) — see [PHOTOS.md](PHOTOS.md) for credits and licences. The page is 1024×1024 and 609 KiB, under the 1 MiB gate, and the build is deterministic: re-running it writes identical bytes. No AI-generated imagery was used anywhere in the entry. The photos are file photos of the places in each story, not taken at the 28 November events themselves.

## The six stories

1. **Houthi missile aimed at Riyadh intercepted** — Saudi air defences shot down a cruise missile aimed at Riyadh overnight; the Saudi-led coalition hit back with strikes on Houthi targets (Reuters).
2. **Airstrike on Myanmar school kills at least 30** — a military airstrike on a school in a rebel-held village in Magway Region killed at least 30 people, including an infant and several schoolchildren (Reuters).
3. **Student protest turns violent in Tirana** — violence broke out at a student-led anti-government protest in Tirana on Independence Day, with police using tear gas and water cannon (Reuters).
4. **Taiwan ruling party gains in local elections** — the DPP won at least nine of 22 cities and counties, flipping Taichung, but the KMT held Taipei as Mayor Chiang Wan-an won re-election (Reuters · AP).
5. **Biggest US bank failure in over two years** — regulators closed Indiana-based United Fidelity Bank, with $5.9bn in assets; First Citizens took over its deposits and its branches reopened on Saturday (FDIC · CNN).
6. **Blast at Afghan school kills 10, wounds 110** — an explosion at a school outside Asadabad in Kunar province killed 10 people and wounded 110, most of them children, after a nearby explosives depot blew up (AP).

All six stories happened, or were first reported, on Saturday 28 November 2026. None repeats the stories of the 26 or 27 November entries. The build script that rendered the page is `build-news-image-20261128.py` (kept outside this repo); the image in this repo is its deterministic output, verified byte-identical across runs.
