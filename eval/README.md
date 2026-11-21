# Evaluation data

The test sets used to measure Second Look.
Results are in [RESULTS.md](RESULTS.md).

## Files

| File | Records | What it is |
| --- | ---: | --- |
| `scam-texts.jsonl` | 200 | Real scam texts from the IMC 2025 smishing dataset |
| `legitimate-texts.jsonl` | 150 | Everyday personal texts from the UCI SMS Spam Collection |
| `business-texts.jsonl` | 60 | Real US business texts (bank alerts, delivery, login codes, pharmacy, government), quoted from the sender's own website |
| `tranco-links.jsonl` | 100 | Ordinary lower-ranked websites from the Tranco list |
| `brand-links.jsonl` | 50 | Official brand and government links |
| `scam-split.json`, `business-split.json` | - | Fixed dev and held-out halves |
| `scam-review.json` | - | Every scam candidate that was rejected, and why |
| `private/phishing-links.jsonl` | 150 | OpenPhish phishing links, kept local |

The `private/` folder is not committed because the OpenPhish terms do not allow sharing the URLs.

## How it was built

`node eval/prepare.mjs` downloads the pinned sources, checks their hashes, and samples them with fixed seeds.
Every sampled scam text was read by hand, and anything that was not actually a scam was swapped out and logged in `scam-review.json`.
The business texts exist because the UCI texts are easy 2012 chat, while real business texts look scammy (links, urgency, dollar amounts).
Each one links to the page it was copied from.

Each set is split in half by hash.
The prompt was written using only the dev halves, then frozen, and the held-out halves were run once for the reported numbers.

## Running it

```sh
npx tsx --env-file=.env.local eval/run.mts all --results-dir eval/results/YYYY-MM-DD
npx tsx eval/summarize.mts --results-dir eval/results/YYYY-MM-DD
```

Runs resume where they stopped and stop at a $5 spend cap.

## Sources

- [IMC 2025 Smishing Dataset](https://github.com/reportsmishing/Smishing-Dataset-IMC25) by Agarwal, Papasavva, Suarez-Tangil, and Vasek, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) by Almeida and Gómez Hidalgo, UCI Machine Learning Repository, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [Tranco](https://tranco-list.eu/list/Y8YQG) list `Y8YQG`, which credits Cisco Umbrella, Majestic, Farsight, the Chrome UX Report, and Cloudflare Radar.
- [OpenPhish Community Feed](https://openphish.com/phishing_feeds.html), September 11, 2026 snapshot, personal use only.
- Business texts: each record's `sourceUrl` points to the organisation's own page.
