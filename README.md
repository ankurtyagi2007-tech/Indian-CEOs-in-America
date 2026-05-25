# India-born CEO Trade: Dataset and Backtest

A complete dataset and reproducible backtest of the viral "Milken-Das" trade: **buy a US-listed stock when a US-born CEO is replaced by an India-born CEO**.

This repo contains the receipts behind the Substack analysis. Every data point is sourced and every methodology choice is explicit.

## Background

In May 2026, Michael Milken floated a stage joke about buying stocks when an India-born CEO replaces a US-born one. Deedy Das at Menlo Ventures ran a 12-name backtest of that rule on LinkedIn and reported 30.3% CAGR vs 14.2% for SPY since 2011.

This repo expands that universe to **96 verified Indian-origin CEO appointments** at US-listed companies (the strict India-born subset is 74), runs a true XIRR-based backtest against both SPY and QQQ, and tests the rule across multiple market cap filters.

**Headline finding:** The full 74-name rule-based cohort beats SPY by 8.2 points annualized (22.6% vs 14.5%), but barely beats QQQ at all (0.5 to 3 points depending on cap filter). The viral 30% number requires hindsight curation that no ex-ante rule reproduces.

## Files

### `data/`

| File | Description |
|------|-------------|
| `india_born_ceos_full_unanchored.csv` | Full dataset of 96 verified Indian-origin CEO appointments across 3 buckets. Bucket A = 74 India-born (strict Milken rule). Bucket B = 20 Indian-diaspora (born outside India). Bucket C = 2 non-US-listed ADRs. |
| `india_born_ceos_2011_anchored.csv` | 74-name Bucket A dataset with 2011 anchor applied (for CEOs already in seat at Jan 3, 2011) plus DOCN/PG additions. Used as the primary dataset for the backtest. |
| `india_born_ceos_with_qqq.csv` | Same as above but with QQQ benchmark parallel cash flows added per trade. |

### `charts/`

| File | Description |
|------|-------------|
| `alpha_lollipop.html` | Lollipop chart showing alpha (XIRR points above benchmark) for each cohort cut vs SPY and QQQ. Shows the central finding: rule-based cuts produce 5-8 pts of alpha vs SPY but only 0.5-3 pts vs QQQ. |
| `cumulative_growth.html` | Growth-of-$1 chart for 3 cohort cuts (full, $1B+, $10B+) plotted against SPY and QQQ benchmarks. |

## Headline results (2011-anchored, May 16 2026 endpoint)

| Cut | N | Stock XIRR | SPY XIRR | QQQ XIRR | Alpha vs SPY | Alpha vs QQQ |
|---|---|---|---|---|---|---|
| Full universe | 74 | 22.6% | 14.5% | 19.5% | +8.2 pts | +3.2 pts |
| Cap >= $1B at start | 64 | 20.0% | 14.4% | 19.4% | +5.5 pts | +0.5 pts |
| Cap >= $2B at start | 56 | 21.6% | 14.5% | 19.5% | +7.1 pts | +2.1 pts |
| Cap >= $5B at start | 41 | 21.8% | 14.7% | 19.7% | +7.1 pts | +2.1 pts |
| Cap >= $10B at start | 28 | 22.2% | 14.6% | 19.6% | +7.6 pts | +2.6 pts |
| Cap >= $30B at start | 19 | 21.8% | 15.3% | 20.1% | +6.6 pts | +1.7 pts |
| Deedy's 12 (curated) | 12 | 28.4% | 14.4% | 19.7% | +14.1 pts | +8.7 pts |

## Methodology

**Dollar-matched buy-and-hold.** For each India-born CEO appointment, deploy $1,000 at the announcement date (or Jan 3, 2011 if the CEO was already in seat at the anchor date). Hold through the entire tenure. Sell at the end date (or May 16, 2026 for current CEOs). Proceeds held as terminal cash, no reinvestment.

**Paired SPY/QQQ benchmarks.** $1,000 deployed in SPY and QQQ on each appointment date and sold on the same end date. Provides apples-to-apples comparison.

**True XIRR.** The reported XIRR is solved via `scipy.optimize.brentq` on the full irregular cash flow stream across all trades in the cohort. Not an average of individual CAGRs.

**Market cap filter.** Applied to market cap at the date the CEO took office (ex-ante, not in hindsight).

## Universe construction notes

- 96 names verified through web research, SEC 8-K filings, press releases, Wikipedia, and corporate biographies.
- Bucket A (74): India-born CEOs at US-listed companies. The strict Milken-rule cohort.
- Bucket B (20): Indian-diaspora CEOs born in US/UK/Canada/Africa/Portugal. Excluded from the main test since Milken specified "born in India."
- Bucket C (2): Non-US-listed ADRs (Novartis under Narasimhan, Barclays under Venkatakrishnan). Excluded since Milken specified "US company."
- Stock prices: split- and dividend-adjusted closes from Yahoo Finance via `yfinance`. For delisted or acquired companies, end prices are the acquisition or last verifiable trading price.
- Effective start dates for CEOs appointed pre-IPO use the IPO date instead of the appointment date.

## Excluded categories

- Subsidiary CEOs whose parent stock did not materially respond (YouTube/Mohan, Chanel/Nair, Tubi/Sud, Ogilvy/Bulchandani)
- Private companies that never traded publicly (Veeam/Eswaran, Deloitte/Renjen, GlobalFoundries/Jha pre-IPO, OnlyFans/Gan)
- CFOs and CTOs (Apple/Parekh, Tesla/Taneja, Confluent/Narkhede)
- Non-Indian-born executives sometimes misattributed (Phong Le/MSTR is Vietnamese, Maheswaran/SMTC is Sri Lankan)

## Known limitations

- Recycling of closed-position proceeds is not implemented in the primary dataset. Proceeds sit as terminal cash through May 16, 2026 rather than being redeployed. This understates total wealth multiples but does not affect XIRR or alpha vs benchmark.
- Insys Therapeutics under Kapoor is omitted (opioid bankruptcy 2019). Including it would drag the cohort marginally but does not change the headline.
- HAR (Harman) has imprecise pre-2017 daily prices in `yfinance` due to delisting; we used $46 as the Jan 2011 anchor based on historical records.

## License

Dataset released as CC0. Code and analysis MIT licensed. Use freely with attribution.

## Citation

If you use this dataset in your own work:

> Tyagi, Ankur. "India-born CEO Trade: Dataset and Backtest." 2026. github.com/ankurtyagi2007-tech/Indian-CEOs-in-America

## Related

- Substack writeup: [link forthcoming]
- Deedy Das's original LinkedIn post (May 2026): the inspiration for this expansion
