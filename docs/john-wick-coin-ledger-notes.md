# John Wick Coin Ledger — Research Notes (v1)

Companion to `john-wick-coin-ledger-v1.csv`. Captures schema decisions, canonical framework, open questions, and the crypto-tracker extension path.

## The coin itself (canonical specs)

- **Material:** Solid gold. Director Chad Stahelski has stated the melt value is approximately $1,200/coin, implying roughly 1 troy oz of gold per coin at historical prices.
- **Obverse:** Lion in stride before a shield, "Ens Causa Sui" ("a cause within itself") and "MMI" (2001) inscribed.
- **Reverse:** Blindfolded woman (Justice figure) with sword, shield, and laurel bouquet, "Ex Unitae Vires" ("from unity comes strength") inscribed.
- **Origin:** Minted by The High Table using a single coin press introduced in *The Continental* TV series. That press is the canon bottleneck — every coin in every scene traces back to it. Frankie Scott's 1970s theft of the press drives the Continental series plot.
- **Minting facility:** *The Mint* in Casablanca, managed by Berrada (JW3), is the modern-era production site.

## The "value" question — how the canon actually treats it

The franchise deliberately refuses a fixed exchange rate. On-screen behavior falls into three patterns:

1. **One coin = one favor** (most common). A drink, a room, a body disposed of — all one coin. The asymmetry is the point.
2. **Stack = exceptional service.** The Cartographer scene (JW009) breaks convention when John pays a handful of coins for three blueprints plus physical keys. Stahelski and Leitch have confirmed the coin functions more like a business card or trust token than priced currency.
3. **Coin-as-IOU / held favor.** Winston gives young Eve a coin in *Ballerina* with no service rendered — she holds it for years before redeeming it. This mechanic blurs the line between coin and the separate **blood oath medallion / marker** system (which is its own thing; not included in this ledger).

This matters for your chart: if you chart coins as commodity (melt value), you get a clean gold-price line. If you chart them as favor-tokens, each transaction has a wildly different "implied value" depending on what was bought. **The tension between those two readings is the whole crypto-tracker joke.**

## Schema rationale

Same confidence discipline as the HolyShirtBalls lane model:

- **Verified** — coin exchange clearly shown on screen or explicitly stated.
- **Implied** — transaction occurred but specific coin count not visible; applied convention of 1 coin per favor.
- **Reported** — sourced from deleted scenes, supplementary material, or wiki synthesis without direct on-screen confirmation.
- **Uncertain** — I couldn't verify from research alone; needs your rewatch.
- **Reference** — not a transaction; included for context (safes, stashes, coin-adjacent currency like Berrada's dog payment).

`coins_numeric` is left blank when the count is genuinely unknown so averages don't get polluted. `coins_paid` keeps the human-readable version ("Stack (~5-8)").

## Known gaps in v1 — flag for rewatch

1. **Chapter 4 coin transactions.** The franchise pivots hard toward cash bounties, the tracker app, and the Marquis's monetary authority. I have low-confidence entries only. A focused rewatch would pin down Osaka, Berlin, and Paris coin usage. This is where v1 is weakest.
2. **Ballerina weapons scene** (JW023). Prague arms dealer — likely coin-paid but I couldn't confirm count.
3. **The Continental series** — I catalogued the press heist and broad period-economy entries but didn't itemize bar/room transactions shown in the background. If you want completeness at that level it's a per-episode pass.
4. **Continental bar scenes** recurring throughout JW1–3. Each drink is technically a coin transaction. Decide if you want to ledger every drink (canonical but low-signal) or only plot-relevant ones.
5. **The Director's crucifix rosary** (JW3) — NOT a coin, but an alternate currency for safe passage. Same canon-adjacent tier as the blood oath medallion. Worth a companion ledger eventually.
6. **Fortnite / video game / comic appearances.** Flagged as non-canonical for now. Your call whether to fold in.

## Real-world value layer (for the crypto tracker)

Approximate gold spot averages by release year (USD/oz) — use for "value at release" calculations:

- 2014 (JW1): ~$1,266
- 2017 (JW2): ~$1,257
- 2019 (JW3): ~$1,393
- 2023 (JW4 + Continental): ~$1,940
- 2025 (Ballerina): ~$2,700–3,000 range
- April 2026 (today): ~$4,830

Assuming 1 oz per coin, the melt-value of the JW1 body-disposal transaction (12 coins) was about $15,200 at the 2014 spot, and is worth roughly $58,000 today. That kind of appreciation is the chart gold (pun accepted).

## Extension path — the CoinChain site

The structure you're describing works cleanly as a three-layer model:

1. **Canon ledger** (this CSV) — every transaction, immutable, source-tagged.
2. **Real-world overlay** — daily gold spot price joined by date. Produces the "chart" view of coin melt-value over time.
3. **In-universe "market" layer** — the fictional crypto-tracker front. Each transaction becomes a "market event" affecting a synthetic price curve. You can model spikes (Viggo's safe: $2M+ in coin reserves implied), crashes (excommunicado = holders lose settlement access), and "whale moves" (the press theft = counterfeiting risk = implied volatility spike).

The fiction writes itself because the canon already treats the coin as both commodity AND membership token. That duality is exactly what makes crypto coverage interesting to parody.

## Next steps (suggested)

1. Verify the v1 ledger — particularly Chapter 4 entries and the Ballerina arms dealer.
2. Decide the canonical tier policy (do deleted scenes and comics count?).
3. Layer in a dates column (specific in-universe dates where stated) so the chart has x-axis granularity beyond just "release year."
4. Extend the schema with a `market_event_type` column once you're building the tracker (body_disposal / hotel_stay / weapons_purchase / favor_redemption / counterfeit_event / etc.) — this becomes your categorical axis.
