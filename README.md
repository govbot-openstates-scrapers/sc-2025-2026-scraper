# South Carolina legislature: 2025-2026 Regular Session, raw scrapes (archived)

**Archived. Nothing runs here.** This repo holds the raw output of Govbot's daily OpenStates scrapes of this
finished session, 2026-12-07 to 2026-12-09, after the session had ended. It is not the data most
people want: **for the bills, votes and text, use [`govbot-archive/sc-2025-2026`](https://github.com/govbot-archive/sc-2025-2026)**, which was formatted from
these scrapes. Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/sc-2025-2026/blob/HEAD/PROVENANCE.md) says
how they were run, formatted and checked.

## What this repo is
- The scrapes: 3 daily runs, 2026-12-07 to 2026-12-09, on GitHub-hosted runners: OpenStates'
  `sc` scraper, `bills`. The last, run [48373062736](https://github.com/govbot-archive/sc-2025-2026-scraper/actions/runs/48373062736), wrote commit [`33973d22`](https://github.com/govbot-archive/sc-2025-2026-scraper/tree/33973d2212727367f8f918947e434c9959bf5da0); nothing was scraped after it.
- The data repo's record from before 2026-12-06 was copied from `govbot-history/sc-legislation-data`, not built from this repo.
- It was `govbot-openstates-scrapers/sc-2025-2026-scraper` until 2026-12-10, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/sc/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).
- `.windycivi/`: the pipeline's own bookkeeping from the scrapes (warning history).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
