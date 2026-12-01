# People's Index, Base Stocks Maxxing (Meme and Community Economies track)

A read-only prototype of a community-directed tokenized-stock index on Base: ten tokenized stocks, equal weight, genesis level 100.00. No index token, no trading.

## Status (1 Dec 2026)
- Submitted: the X post with the demo video is live, and the official submission form has been submitted. Official deadline: 12 Dec 2026 UTC (13 Dec 07:59 WITA).
- Week 1 polls closed: IN 0 votes; OUT 0 votes. No rebalance under the published zero-vote rule. All ten genesis holdings and quantities remain unchanged. Zero turnout is not community consensus. Final status checked: 1 Dec 2026 22:17 WITA (14:17 UTC), both polls show 0 votes, Final results (screenshot).
- Genesis was selected by liquidity, not by a community vote. X polls are not on-chain and not Sybil-resistant. Real community proof needs other real voters.

## Snapshot
- Ten original holdings and genesis quantities unchanged. Genesis level 100.00, basket and genesis hashes preserved.
- Week 0 valuation: prices for all ten at Base block 61666850 (24 Nov 2026 12:35:45 UTC), NAV 97.0271 (-2.9729% vs genesis), 100% holding coverage, nine official NAV feeds.
- Pool discovery, liquidity and ballot candidates come from the earlier 24 Nov 11:38 UTC census. No new whole-market scan is claimed.
- Snapshot pool reads are single-endpoint. NAV and registry checks compare endpoints. The live page requires two matching responses.

## Evidence in this repo
- `evidence/peoples-index-engine-evidence.zip`: engine, baskets, outputs and the QA script. QA 10/10 PASS when run on this archive on 1 Dec 2026. To re-run: unzip, then `cd peoples-index/engine && python3 index_qa.py`. Needs Python 3 and Google Chrome or Chromium (the card is re-rendered and compared byte for byte, so another Chrome build may fail that one check). See RUN-QA.txt inside.
- `evidence/nav_latest.json`: the NAV file (computed 24 Nov 2026 12:38 UTC) behind the card.
- `evidence/card_genesis.png`: the share card shown on the page.

## Links
- https://dannytungadi5.github.io/peoples-index/
- https://dannytungadi5.github.io/peoples-index/live.html

Informational only. Not financial advice.

## Week 1 valuation scope
The Week 0 valuation remains an archived snapshot at Base block 61666850 (24 Nov 2026 12:35:45 UTC), NAV 97.0271. It is not a Week 1 closing NAV. The live companion reprices the unchanged genesis quantities at its displayed pinned block. No new closing valuation is claimed.

Poll evidence:
- IN: https://x.com/Alexrudiatt/status/2125229955261120617
- OUT: https://x.com/Alexrudiatt/status/2125229958884933906
- Rules: https://x.com/Alexrudiatt/status/2125229924369973752

Poll screenshot (both polls, "Final results", 0 votes each, 1 Dec 2026 22:17 WITA): `evidence/2-poll-final-2026-12-01.jpg`

Last refreshed: snapshot data is Week 0 (24 Nov 2026). "No anchor" on a holding (today MUc) means it has no official NAV feed, so no NAV gap is shown; nine of ten holdings have one.
