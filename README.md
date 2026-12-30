# AI video model prices per second

What AI video models cost per second of video, checked by hand against each model maker's own pricing page and updated monthly.
Covers Seedance, Kling, Veo, Wan and Gemini Omni.

- `prices.csv`: the current edition (checked December 30, 2026)
- `history.csv`: every edition so far
- Live page with sources, method and cost per finished ad: https://hadriasystems.com/ai-video-price-index

## A few rows (720p, model maker's own price)

| Model | Setting | USD per second |
|---|---|---|
| Veo 3.1 Lite | 720p, with audio | $0.05 |
| Gemini Omni 1.2 Flash | 720p, with audio | $0.070 |
| Kling 3.0 | 720p, with audio | $0.126 |
| Seedance 2.0 | 720p | $0.15 |
| Seedance 2.5 | 720p | $0.231 |
| Veo 3.1 | 720p or 1080p, with audio | $0.40 |

## How it's checked
Every official price links to the page it came from, with the date it was read. The `typical_*` columns are common plan prices
at credit studios and per-video tools, which are not named. `our_pipeline_api` is the API Hadria Systems builds on.

## Disclosure
Published by Hadria Systems, which builds AI video ad systems and makes AI UGC ads. Hadria may earn a referral fee from the API in the
`our_pipeline_api` column.

## License
CC BY 4.0. Use it anywhere; credit "Hadria Systems" and link https://hadriasystems.com/ai-video-price-index
