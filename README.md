# Quant-HFT-Market-Research

## Quant & HFT Firms: Market Size, Players, Geography and Market Evolution

> **Deep-research snapshot, as of 6 December 2026.**
> Most large quant/HFT firms are private and do not publish accounts. Many figures below come from regulatory filings, company releases and *anonymous-source press reports* (Reuters, Bloomberg, FT). Confidence levels are flagged throughout. Numbers in `[n]` map to the [Sources](#sources) section at the bottom.

---

## Table of contents

1. [Executive summary](#1-executive-summary)
2. [Definitions: what counts as "quant / HFT"](#2-definitions-what-counts-as-quant--hft)
3. [Market size](#3-market-size)
4. [Who the players are and their market shares](#4-who-the-players-are-and-their-market-shares)
5. [Geography: where firms are based](#5-geography-where-firms-are-based)
6. [Markets and exchanges they operate in](#6-markets-and-exchanges-they-operate-in)
7. [How the market evolved](#7-how-the-market-evolved)
8. [Has liquidity increased or decreased?](#8-has-liquidity-increased-or-decreased)
9. [Economics, capital, talent and technology](#9-economics-capital-talent-and-technology)
10. [Other angles worth tracking](#10-other-angles-worth-tracking)
11. [Data gaps and how to treat the numbers](#11-data-gaps-and-how-to-treat-the-numbers)
12. [Sources](#sources)

---

## 1. Executive summary

- **The real revenue pool is far larger than "market research" reports claim.** Non-bank trading firms (market makers and prop shops) earned a record **~$114bn in 2025** (+45-46% YoY), split into ~$84.3bn proprietary trading/investing and ~$30.2bn market making [10][18]. Third-party "HFT market size" reports put the market at only ~$6-13bn because they measure something narrower (mostly technology/vendor spend); see [3.4](#34-why-market-research-reports-disagree-by-2-3x-and-undercount-reality).
- **Banks still have the larger pool** (~$260.7bn trading revenue in 2025, +13%) but are losing share [10]. On the two reported figures alone, non-banks are roughly 30% of the combined pool (my arithmetic; denominators differ by source).
- **Extreme concentration at the top.** Jane Street (~$39.6bn), Hudson River Trading (~$12.3bn) and Citadel Securities (~$12.2bn) alone were ~$64bn, about **56% of the $114bn pool** if the scopes match [8]. Jane Street's 2025 revenue exceeded JPMorgan's reported trading revenue ($35.8bn) [8].
- **Headquarters are overwhelmingly US-based**, with a strong Dutch cluster (Optiver, IMC, Flow Traders), London (XTX Markets), and fast-growing Asian hubs and local quant ecosystems (India, Hong Kong/Singapore, China's domestic quant funds).
- **Evolution:** HFT share of US equity volume peaked at roughly 56-61% in 2009, settled near ~50% from about 2010, while *profits per share collapsed* (US equity HFT revenue estimated at ~$7.2bn at peak, under $1bn by 2017) [28]. Since 2020 the industry has re-accelerated on retail flow, 0DTE options, ETFs, volatility and expansion into bonds/Treasuries, crypto and prediction markets.
- **Liquidity is cheaper but thinner.** Quoted spreads are far tighter than the pre-decimalization era, but several 2026 industry reports show *displayed depth falling* even as volume hits records, and a larger share of volume is off-exchange or internalized [32][34][35].
- **2026 is another strong, but more volatile, year.** Q1 2026 revenue for Jane Street + Citadel Securities + HRT was ~$27bn [10]. Jane Street reportedly posted its first losing month since 2016 in July 2026 but remained above its full-year 2025 record year-to-date (press report; unconfirmed) [11].

---

## 2. Definitions: what counts as "quant / HFT"

The word "quant" covers four overlapping businesses with very different economics. Mixing them is the main reason published numbers conflict.

| Segment | What they do | Typical examples | How size is measured |
|---|---|---|---|
| **Electronic market makers / HFT** | Quote both sides, earn spread + rebates, very short holding periods | Citadel Securities, Jane Street (market-making arm), HRT, Optiver, IMC, SIG, Virtu, Flow Traders, XTX, Jump, Tower | Net trading revenue, share of volume |
| **Proprietary trading firms** | Trade own capital, mix of market making, stat-arb and longer-horizon positions | Jane Street, DRW, Tower, Akuna, Headlands, Quantlab | Net trading revenue |
| **Quant / systematic hedge funds** | Manage outside capital with systematic models | Renaissance, Two Sigma, D.E. Shaw, AQR, Man AHL, Qube, CFM, WorldQuant, PDT | AUM, performance fees |
| **Infrastructure / vendors** | Sell speed, data, hardware, software to the above | FPGA vendors, colocation, microwave networks, data vendors | Vendor revenue (what most "HFT market" reports measure) |

Note: Jane Street and others are often filed under "HFT" but much of their revenue comes from longer-horizon positions and private-company stakes, not microsecond scalping [8][19].

---

## 3. Market size

### 3.1 The top-down revenue pool (most reliable "market size")

Source: Crisil Coalition Greenwich analysis reported by the FT, via Hedgeweek [10].

| Metric (2025) | Value | YoY |
|---|---|---|
| Non-bank trading firm revenue (total) | **~$114bn** | +45-46% |
| of which proprietary trading / investing | ~$84.3bn | ~+60% |
| of which market making | ~$30.2bn | +20% |
| Bank trading revenue (comparison pool) | ~$260.7bn | +13% |
| Q1 2026: Citadel Securities + Jane Street + HRT combined | ~$27bn | n/a |

Caveats: (1) The prop-trading line includes mark-ups on private investments (Jane Street benefited from gains on stakes in AI companies including Anthropic) [8][10]; (2) Crisil Coalition Greenwich itself flagged that it is unclear whether this is a structural shift or a cyclical peak [10]; (3) secondary commentary variously frames non-banks as "about one-fifth" of a wider trading pool and "~10% of global FICC revenue", so the *denominator* matters [19].

### 3.2 Bottom-up: disclosed or reported firm revenues (2025)

| Firm | HQ | 2025 revenue metric | Value | Profit / other | Confidence |
|---|---|---|---|---|---|
| **Jane Street** | New York, US | Net trading revenue | **$39.6bn** (2024: ~$20.5bn) | ~3,500 staff; no outside capital | Medium (anonymous sources, Reuters) [8][19] |
| **Hudson River Trading** | New York, US | Trading revenue | **~$12.3bn** | Q3 2025 alone ~$3.7bn (+81% YoY) | Medium [8] |
| **Citadel Securities** | Miami, US | Trading revenue | **~$12.2bn** (+25% vs $9.7bn in 2024) | EBITDA ~$6.5bn | Medium-high (Bloomberg) [9] |
| **Optiver** | Amsterdam, NL | Net trading income | **EUR 4.556bn** (+30%) | Net profit EUR 1.769bn; equity EUR 5.49bn | High (company release) [12] |
| **IMC** | Amsterdam, NL | Net trading revenue | **$3.12bn** (+40%) | Net profit $968m; equity $2.58bn | High (company release) [13] |
| **XTX Markets** | London, UK | Combined net revenue, 3 UK entities | **GBP 3.93bn** (+43%) | Pre-tax ~GBP 2.3bn combined; <200 staff | High, but may include intra-group flows [14] |
| **Virtu Financial** | US (NYSE-listed) | Total revenue | **$3.63bn** | Net income $912.3m; Q2 2026 revenue $1.19bn | High (public filings) [15] |
| **Flow Traders** | Amsterdam, NL | Net trading income | **EUR 485.8m** (+4%) | Net profit EUR 133.6m; trading capital EUR 1.04bn; ETP value traded EUR 1.94tn | High (public) [16] |
| SIG, Jump, DRW, Tower, Two Sigma Securities, Akuna, Wolverine, etc. | US | Not disclosed | n/a | n/a | n/a |

### 3.3 Concentration visual

```mermaid
pie showData title Non-bank trading revenue pool 2025 (~$114bn, $bn)
    "Jane Street" : 39.6
    "Hudson River Trading" : 12.3
    "Citadel Securities" : 12.2
    "All other non-bank firms" : 49.9
```

*Top 3 share of the pool ≈ 56% (39.6 + 12.3 + 12.2 = 64.1 / 114). Treat as indicative: the Reuters firm figures and the Coalition Greenwich pool may not use identical definitions.*

### 3.4 Why market research reports disagree by 2-3x (and undercount reality)

| Publisher | Market | Base-year figure | Forecast |
|---|---|---|---|
| IBISWorld | US HFT industry | ~$6.1bn (2025/2026), roughly flat to declining 2020-25 | n/a [1] |
| Global Growth Insights | Global HFT | $6.99bn (2025) -> $7.85bn (2026) | $22.1bn by 2035 [4] |
| DIResearch | Global HFT | $9.07bn (2026) | $21.1bn by 2033 [5] |
| Fortune Business Insights | Global HFT | $12.04bn (2025) -> $12.98bn (2026) | $23.7bn by 2034 [2] |
| The Business Research Company | Global HFT | $13.38bn (2025) | $21.5bn by 2030 [3] |
| Mordor Intelligence | Global *algorithmic* trading | $20.23bn (2026) | $29.5bn by 2031 [6] |
| Fortune Business Insights | Global *algorithmic* trading | $2.72bn (2026) | $4.3bn by 2034 [2] |
| Roots Analysis | HFT *servers* only | $0.8bn (2025) -> $1.0bn (2026) | $2.4bn by 2035 [7] |

**Why this table is low-confidence:** the same segment ranges from ~$2.7bn to ~$20bn depending on publisher, and every figure is *smaller than the 2025 revenue of Jane Street alone*. These reports are best read as measures of technology/vendor spend or narrow industry definitions, not of trading profit pools. Use them for growth-rate direction only. Fortune BI also reports market making as ~61% of the HFT market and the US as ~41% share [2].

### 3.5 Market size split by country

No authoritative country-level split of trading profits exists, because revenue is booked in many legal entities and venues. Two proxies:

**(a) By firm headquarters, 2025 disclosed/reported revenue (illustrative arithmetic only).**
Assumptions: EUR/USD ~1.13 and GBP/USD ~1.32 (approximate 2025 averages); Virtu uses *total revenue*, not net trading revenue; shares are of the ~$114bn pool.

| HQ country | Named firms included | Approx. USD | Approx. share of $114bn |
|---|---|---|---|
| United States | Jane Street, HRT, Citadel Securities, Virtu | ~$67.7bn | ~59% |
| Netherlands | Optiver, IMC, Flow Traders | ~$8.8bn | ~8% |
| United Kingdom | XTX Markets | ~$5.2bn | ~5% |
| Undisclosed / other | SIG, Jump, DRW, Tower, Two Sigma Securities, Akuna, crypto MMs, Asian firms, scope differences | ~$32bn (residual) | ~28% |

**(b) By where activity happens** (see [Section 6](#6-markets-and-exchanges-they-operate-in)): the US is by far the largest profit venue, followed by Europe; India is the largest by *contract count*; Japan has high measured HFT participation; China is dominated by domestic quant funds.

---

## 4. Who the players are and their market shares

### 4.1 Tiering

| Tier | Firms | Notes |
|---|---|---|
| **Tier 1 (mega-scale)** | Jane Street, Citadel Securities, Hudson River Trading | ~56% of non-bank revenue pool; each > $10bn revenue in 2025 |
| **Tier 2 (multi-$bn)** | Optiver, IMC, XTX Markets, Virtu, SIG, Jump, DRW, Tower, Two Sigma Securities, Flow Traders | Mixed disclosure; Optiver/IMC/XTX/Virtu each in the ~$3-5bn range |
| **Tier 3 (specialists)** | Akuna, Belvedere, Headlands, Quantlab, Wolverine, Tibra, Old Mission, Radix and others | Often options, futures or regional specialists |
| **Crypto-native** | Wintermute, GSR, Galaxy, Jump Crypto | Wintermute cites >$3.5tn annual volume across 70+ venues [49] |

How many firms? Vendor reports commonly say "200+ globally", but there is no authoritative census, and the number depends on the HFT definition (Ken Research, low confidence). A useful historical anchor: a 2009 SEC analysis found ~2% of ~20,000 trading firms generated ~73% of US equity order volume [29].

### 4.2 Market shares we can actually source

| Metric | Firm | Value | Source / confidence |
|---|---|---|---|
| Share of US-listed retail volume | Citadel Securities | ~35% (self-reported) | [17] medium-high |
| Share of all US equity volume | Citadel Securities | ~one quarter (self-reported) | [18] medium |
| Share of US equity volume | Jane Street | >10% (newsletter claim) | [19] low-medium |
| Share of US equity volume | HRT | ~5% (older WSJ-sourced estimate) | [Medium article citing WSJ] low, dated |
| Share of cleared US options contracts | Jane Street | ~8% (~1bn contracts, 2024) | [19] medium |
| Retail options payment-for-order-flow | SIG vs Citadel Securities | SIG ~1/3 of Citadel's, vs ~2/3 five years ago | [19] medium |
| Share of US options market making | Banks | Morgan Stanley sold the last major bank on-exchange US options MM business to Citadel Securities | [18] medium |
| Share of electronic interdealer Treasury volume | Principal trading firms (all) | ~61-62% | [30] high, 2019 data |
| Share of total US cash Treasury volume | Principal trading firms (all) | ~21% | [30] high, 2019 data |
| Share of non-bank pool | Jane Street / HRT / Citadel Securities | ~35% / ~11% / ~11% | Derived from [8][10] |

### 4.3 Quant hedge funds (assets under management)

Figures differ because publishers define "hedge fund assets" differently (discretionary vs all strategies, date, firm-wide vs hedge fund strategies).

| Firm | HQ | Pensions & Investments (30 Jun 2025) | With Intelligence (Jun 2025) | Style |
|---|---|---|---|---|
| AQR | Greenwich, US | $51.0bn | $77.6bn | Quant |
| Man Group | London, UK | $66.5bn hedge fund strategies; **$270.9bn firm-wide (30 Sep 2026)** | $66.5bn | Quant / multi-product |
| D.E. Shaw | New York, US | $60.4bn | $65.8bn | Quant / multi-strategy |
| Two Sigma | New York, US | $51.0bn | $64.8bn | Quant |
| Renaissance Technologies | East Setauket, US | $46.0bn | n/a | Quant |

Sector facts: Billion Dollar Club hedge fund assets rose ~19% to **$4.05tn across 579 managers** at end-2025, and quant-focused hedge funds grew ~30% on average in 2025, the fastest of any strategy [43]. AQR added over $50bn of hedge fund AUM in 2025 and became the largest in that ranking [43]. P&I's 2026 ranking, published October 2026, put the multi-strategy firms D.E. Shaw and Millennium first and second [45].

### 4.4 China's domestic quant sector (largest non-Western cluster)

| Metric | Value | Confidence |
|---|---|---|
| China quant fund AUM, end-2022 / 2023 / 2024 | ~1.5tn / 1.92tn / 1.13tn yuan (fall after crackdown on HFT and short-selling) | Medium [46] |
| China quant fund AUM, end-2025 | ~3.22tn yuan (~$474bn) per one report; ~2.6tn yuan (~$384bn) per a Bloomberg-cited summary | Low-medium; sources conflict [46] |
| China private fund industry, April 2026 | record 23.5tn yuan (~$3.5tn) | Medium [47] |
| Securities-focused quant managers above 10bn yuan, April 2026 | 71 | Medium [47] |
| Leaders | High-Flyer (Hangzhou), Ubiquant, Minghong, Yanfu | [47] |
| Recent stress | A High-Flyer fund reportedly fell 15.7% in the week ending 17 July 2026 amid a chip-stock selloff | Low-medium, secondary reporting |

---

## 5. Geography: where firms are based

| Region | Hubs | Notable firms | Characteristics |
|---|---|---|---|
| **United States** | New York, Chicago, Miami (Citadel moved HQ there), Austin | Jane Street, HRT, Citadel Securities, SIG, Jump, DRW, Tower, Virtu, Two Sigma | Largest profit pool; origin of modern HFT; most firms self-capitalized |
| **Netherlands** | Amsterdam (large Chicago offices too) | Optiver, IMC, Flow Traders | Options and ETP specialists; Optiver/IMC both reporting multi-$bn results |
| **United Kingdom** | London (King's Cross) | XTX Markets, Man Group, Marshall Wace, Wintermute (crypto) | XTX is a leading ML-driven FX/equities liquidity provider |
| **France** | Paris | CFM, Qube Research & Technologies (Paris/London) | Quant fund base; With Intelligence notes CFM has been overtaken as the largest non-UK European HQ'd manager by DNCA [43] |
| **India** | Mumbai, Gurugram, GIFT City | Offices of Optiver, IMC (new Mumbai office), HRT, Tower, Jump, Citadel Securities plus local firms | Largest derivatives market by contract count; hiring hub |
| **Hong Kong / Singapore / Australia** | HK, Singapore, Sydney | IMC (major Hong Kong expansion), Tibra, regional offices of US/NL firms | Hubs for APAC execution and trading |
| **China** | Hangzhou, Shanghai, Beijing | High-Flyer, Ubiquant, Minghong, Yanfu | Domestic quant ecosystem; foreign HFT firms largely absent; heavy regulation |
| **Japan** | Tokyo | Mostly overseas HFT firms plus domestic | Regulator registers "high-speed traders" |

Evidence for the India push: IMC's 2025 report cites a Mumbai office move and Hong Kong expansion [13]; TAIFEX volume rose 27% YoY in H1 2026 with foreign institutions above 40% participation for the first time (LinkedIn commentary, low confidence).

---

## 6. Markets and exchanges they operate in

### 6.1 Footprint by market (HFT / algo share and notable stats)

| Market / venue | HFT or quant footprint | Vintage | Confidence |
|---|---|---|---|
| **US equities** | HFT roughly ~50% of volume since ~2010 (peak ~56-61% in 2009); Citadel Securities alone claims ~one quarter of volume | 2009-2026 | Medium [18][28][29] |
| **US off-exchange venues (TRF)** | 50.6% of consolidated volume in 2025, the first year above half; 2026 shifted back toward lit venues | 2025-26 | High [32][35] |
| **US retail equity flow** | Citadel Securities ~35% of US-listed retail volume | 2026 | Medium-high [17] |
| **US listed options** | Record 61m contracts ADV in 2025; single-day record 110m (10 Oct 2025); Cboe's four options exchanges 4.6bn contracts; one in three US options now expire same day; SPX 0DTE = 59% of SPX volume | 2025-26 | High [17][41][42] |
| **US futures (CME)** | Record 28.1m ADV in 2025; Treasury futures/options record 8.3m ADV; crypto futures 278k ADV (~$12bn notional) | 2025 | High [40] |
| **US Treasuries (cash)** | PTFs ~61% of electronic interdealer volume, ~21% of total; electronic volume ~doubled 2022-26 per TBAC | 2019 (shares), 2026 (volume) | High but dated [30][31] |
| **Japan (TSE/OSE)** | High-speed traders recently around the high-30% range of trading value (FSA, through June 2026); algorithmic trading ~70% of value in an earlier FSA study | 2021-26 | High [25][26] |
| **European equities** | 24% of value traded (flag method) to 43% (upper bound by order lifetime) in ESMA's 2014 sample; Cboe Europe record EUR 12.8bn ADNV in 2025 | 2014 (shares) | Dated [27] |
| **India derivatives (NSE/BSE)** | Prop firms ~60% of derivatives turnover and ~50% of options (July 2025); NSE >82% of global contract volume in 2024, ~51% after curbs; algo >50% of equity turnover; SEBI says 99% of FPI and prop profits come from algo entities | 2025-26 | Medium [20][22][24] |
| **China A-shares** | Quant funds are a major share of turnover; regulators define HFT thresholds (e.g. very high order/cancel counts per account per second or per day) and cap speed | 2024-26 | Medium; trading share not reliably published [48] |
| **Global exchange-traded derivatives** | 2025: 88.65bn options (-50.3%, Indian options crackdown) and 30.64bn futures (+8.6%); 2026 YTD to Oct: 93.81bn options (+30.9%) and 32.4bn futures (+27.9%); Oct 2026 monthly record-scale 14.15bn contracts | 2025-26 | High [37][38][39] |
| **Crypto and prediction markets** | Wintermute, Jump, Galaxy, SIG active; Kalshi + Polymarket volume ~$60bn+ in 2026 (monthly $20-25bn) | 2026 | Medium [49][50] |
| **Tokenized assets** | Flow Traders opened a 24-hour OTC desk for tokenized stocks and gold (March 2026); Virtu works with BitGo | 2026 | Medium [15] |

### 6.2 Venues by firm type (rule of thumb)

- **Retail wholesalers / internalizers:** Citadel Securities, Virtu, Jane Street (growing), HRT, G1 (Susquehanna-linked) receive routed retail flow from brokers such as Robinhood and IBKR (FINRA Rule 606 reports).
- **ETF and options specialists:** Jane Street, Optiver, IMC, SIG, Flow Traders, Wolverine.
- **FX / rates / bonds:** XTX Markets, Citadel Securities, Jane Street (corporate bonds, Treasuries), Virtu, DRW.
- **Futures and commodities:** DRW, Jump, Tower, IMC (opening an energy-trading business via a new Aarhus office).
- **Crypto and prediction markets:** Wintermute, Jump, Galaxy, SIG, plus some traditional firms (Flow Traders).

---

## 7. How the market evolved

| Period | What happened | Key numbers |
|---|---|---|
| **1983-2000** | Nasdaq introduces fully electronic trading; ECNs and decimalization later compress spreads | HFT under ~10% of US equity orders in early 2000s |
| **2005-2009** | Reg NMS (2005-07) fragments and electronifies equity markets; HFT surges | NYSE volume up ~164% 2005-09; US HFT share peaks ~56-61% (Tabb) in 2009 |
| **2008-2012** | Financial crisis; Europe's HFT peaks ~a year after the US; Asia is 5-10% | Europe ~38-41% of value traded; Asia 5-10% (2010 BoE estimate) |
| **2010-2017** | Flash Crash (2010), regulatory scrutiny, margin compression; many firms exit or consolidate | US equity HFT profits est. ~$7.2bn peak to <$1bn by 2017 (Tabb via IG); other estimate ~$5bn (2009) to ~$1.25bn (2012) |
| **2012-2016** | Options market-making consolidates | Six leading firms exited automated options MM since 2012 per WSJ; KCG left 2015, UBS 2016 [52] |
| **2017-2019** | Equity HFT share around ~50%; Treasuries become PTF territory | PTFs ~61% of electronic interdealer Treasury volume [30] |
| **2020-2022** | Retail boom, meme stocks, daily options expirations launch (2022) | 0DTE roughly doubled its share of listed options since launch [17] |
| **2023-2024** | Citadel Securities and Jane Street pull retail wholesaling and ETF/options flow from older incumbents; Jane Street 2024 ~$20.5bn; CS ~$9.7bn | [9][19] |
| **2025** | Record year: non-bank revenue +45% to ~$114bn; Jane Street $39.6bn passes JPMorgan; Morgan Stanley's options MM business goes to Citadel Securities; SEBI crackdown on Jane Street (July) hits Indian F&O volumes; round lot reform (Nov 2025) | [8][10][18][23] |
| **2026** | Q1 revenue ~$27bn for the big 3; July volatility; SEC proposes to roll back core Reg NMS rules and delays 2024 tick-size/access-fee reforms (11 Jun 2026); prediction markets, tokenization and AI compute spending expand | [10][11][36] |

### Specific regulatory and structural events

- **India (SEBI vs Jane Street):** In July 2025 SEBI barred Jane Street and impounded ~INR 4,843.5 crore of alleged illegal gains over alleged index manipulation; Jane Street denies the allegations [21][23]. Index options notional turnover fell from ~INR 601tn to ~INR 472.5tn between 3 July and 10 July 2025, although monthly F&O volumes in July still rose 10% on the prior month [21]. Individual derivatives traders fell 18% to 87.5 lakh in FY26, the first annual decline in a decade (SEBI study, 20 Aug 2026) [22]. As of May 2026 the final order was reportedly still pending; check for updates [23].
- **China:** The "quant quake" and crackdown on HFT and short-selling coincided with AUM falling from 1.92tn yuan (2023) to ~1.13tn yuan (2024), followed by a sharp rebound in 2025-26 [46].
- **US:** Round-lot reform took effect 3 Nov 2025; the SEC proposed on 11 June 2026 to roll back Rule 611-style order-protection requirements and delayed 2024 tick-size and access-fee amendments [33][36].
- **Japan:** The FSA runs a registration regime for "high-speed traders" and publishes statistics on their share of trading value [25].

---

## 8. Has liquidity increased or decreased?

**Short answer: it depends on which dimension you measure. Trading is cheaper at the top of the book, but depth is thinner and more concentrated in fewer firms.**

| Dimension | Direction | Evidence |
|---|---|---|
| **Trading volume** | Up strongly | Record US options volume (61m ADV in 2025), record global ETD volumes in 2026, record equity volumes in 2026 [37][38][42] |
| **Quoted bid-ask spreads (long run)** | Down a lot vs pre-2000s | Academic consensus that HFT market makers narrow spreads in normal conditions (from the academic literature; not re-retrieved here) |
| **Spreads (recent)** | Mixed | Round lot reform narrowed spreads sharply; one analysis showed a further ~30% narrowing by March 2026 vs Nov 2025 [33]; but Liquidnet's Q2-Q3 2026 reports describe elevated bid-offer spreads [34][35] |
| **Displayed depth** | Down | April 2026 average depth of book was 32% below January 2025 [35]; Q3 2026: top-500 displayed depth at its lowest level of the year [34]; Cboe notes spreads narrowed at the cost of depth [Cboe April briefing] |
| **Trade size** | Down | Liquidnet reports shrinking trade sizes [34] |
| **Venue fragmentation** | Up | Off-exchange 50.6% of US volume in 2025; pre/post-market 14.5% of June 2026 volume [32][34] |
| **Treasury market liquidity** | Improved | TBAC (Aug 2026): order-book depth strengthened over five years; fewer spikes in execution cost; electronic trading volume up ~100% 2022-26 [31] |
| **Concentration of liquidity providers** | Up | Top 3 ~56% of non-bank pool; Morgan Stanley (last major bank) exited US options MM; 2% of firms produced ~73% of order volume as early as 2009 [8][18][29] |
| **Profit per unit of liquidity** | Down (long run) then up (since 2020) | Equity HFT revenue collapsed ~86% from peak to 2017; 2025 reversal as volatility and retail flow rose [28][10] |

**Risk signals:** liquidity can be conditional ("ghost liquidity" in stress). Notable stress episodes include the 2010 Flash Crash, the October 2014 Treasury flash rally, the August 2015 ETF dislocations, March 2020, and April 2025 tariff turmoil (Treasury ADV ~$1.14tn in the window around 25 Mar-2 Apr). In 2026 the main concerns are crowding (China quant funds) and single-firm concentration (the Jane Street July 2026 loss is a reminder that the biggest liquidity providers can lose heavily) [11][47].

---

## 9. Economics, capital, talent and technology

### 9.1 Business models

- **Market making / spread capture:** most of ~$30bn market-making revenue in 2025 [10].
- **Statistical arbitrage and proprietary strategies:** the bulk of 2025 revenue growth (~$84bn) [10].
- **Retail wholesaling / internalization:** Citadel Securities, Virtu, Jane Street, HRT, G1; price improvement in exchange for order flow (payment for order flow in options is a live policy issue).
- **ETF arbitrage and creation/redemption:** Jane Street, Flow Traders, Optiver, IMC (ETFs ~$20tn market).
- **Principal investments:** Jane Street's capital-markets unit invests in private companies; mark-ups boosted 2025 profits [8].

### 9.2 Capital structure

| Firm | Capital notes |
|---|---|
| Jane Street | No outside capital [8] |
| Optiver | Total equity EUR 5.49bn (end-2025) [12] |
| IMC | Equity $2.58bn; first debt issuance in 2025 (Term Loan B $500m, upsized to $650m) [13] |
| HRT | $2.35bn senior secured term loan due 2030 (late 2024) [19] |
| Flow Traders | Trading capital EUR 1.04bn, return on average trading capital 53% [16] |
| Citadel Securities | 2025 EBITDA ~$6.5bn [9] |

### 9.3 People and pay

- Jane Street ~3,500 employees; its Q3 2025 compensation and benefits expense was $1.94bn, up 63% YoY. Citadel Securities ~1,700 staff with Q3 2025 compensation of ~$855m (about $0.5m/head quarterly) [51][8]. XTX had fewer than 200 full-time staff but ~GBP 580m of estimated corporation tax for 2025 [14].
- HRT reportedly spends ~$1bn a year on AI compute [51].

### 9.4 Technology and latency

- Exchanges keep pushing speed: NSE introduced nanosecond-level order acknowledgements in April 2026 [7].
- HFT server market is small (~$1bn in 2026) but growing ~10% a year; x86 processors hold ~80% share, FPGAs for ultra-low-latency [7].
- Edge has shifted from raw speed (2005) to execution (2015) to infrastructure, data, financing and AI (2025+) (industry commentary).

---

## 10. Other angles worth tracking

1. **Banks fighting back:** Goldman and others are pushing anonymized/"all-to-all" institutional trading products to win flow back; Goldman posted record equities revenue of $5.3bn in Q1 2026 [18].
2. **Moving into bank territory:** Jane Street in corporate bonds and Treasuries; Citadel Securities in interest-rate swaps and institutional services; XTX in spot FX [18].
3. **Retail growth:** self-directed accounts hold ~$12tn of US equities (~10% of value) but ~20% of volume (Goldman estimate) [18].
4. **0DTE as a structural driver:** ~1 in 3 US-listed options expire the same day; nearly half of Citadel Securities' retail options volume is 0DTE [17].
5. **Prediction markets and crypto:** Jump (equity stakes in return for market making), SIG, Wintermute and Galaxy; regulatory risk is high (five countries moved against Kalshi/Polymarket in 2026) [49][50].
6. **Tokenization / 24-hour markets:** early, but liquidity providers are building OTC desks for tokenized stocks and gold [15].
7. **Regulation to watch:** SEC Reg NMS rollback proposal and delayed tick-size reforms; SEBI's algo framework (mandatory for brokers from 1 April 2026) and Jane Street case outcome; CSRC speed/threshold rules; PFOF scrutiny; EU MiFID II algorithmic-trading rules.
8. **Cyclicality risk:** Coalition Greenwich is unclear whether 2025-26 is a structural or cyclical peak. Volatility, tariffs and the AI-equity rally drove recent profits [10].
9. **AI arms race:** HRT's compute spend, quant funds adopting ML (more than 60% of Chinese quant funds reportedly use some AI/ML) [46].
10. **Crowding risk in quant equity:** the China selloff of July 2026 and past "quant quakes" illustrate correlated deleveraging.

---

## 11. Data gaps and how to treat the numbers

| Issue | Implication |
|---|---|
| Firms are private; leaks rely on anonymous sources | Treat Jane Street / HRT / Citadel Securities numbers as "reported", not audited |
| "HFT" has no universal definition (regulators use order-rate, latency, holding period, strategy tests) | Market share numbers differ by 2x depending on method (ESMA: 24% vs 43%) |
| Market research "HFT market size" is $2.7bn-$20bn depending on publisher | Do not use it as the profit pool; use Coalition Greenwich pool (~$114bn) and firm filings |
| Revenue is booked across entities and jurisdictions | A true country/exchange profit split is not available; use the proxies in 3.5 and Section 6 |
| Several share-of-volume stats are older (Treasuries 2019; ESMA 2014; HRT's ~5%) | Flagged as dated in the tables |
| 2026 figures are partial (YTD, anonymous) | Re-check after annual reports arrive in Q1-Q2 2027 |
| Quant fund AUM differs by publisher and definition (hedge-fund-only vs firm-wide) | Show both ranges |
| Some retrieved sources are low-quality (aggregator blogs, social posts) | Marked low-confidence in the text; verify before citing externally |

**Suggested next steps if you want to extend this repo:** (1) pull FINRA Rule 606 / 605 quarterly reports for wholesaler routing shares; (2) pull FINRA TRACE Treasury participant-type volumes; (3) track FIA monthly ETD reports for country/exchange volume; (4) add SEBI's annual F&O study; (5) refresh firm revenues after annual filings (Companies House, Dutch filings, Virtu 10-K).

---

## Sources

Compiled from web research on 6 December 2026. Confidence varies; primary sources (company releases, regulators, exchanges) are preferred where available.

**Market-size reports (vendor/market-research):**
- [1] IBISWorld, High Frequency Trading in the US: https://www.ibisworld.com/united-states/industry/high-frequency-trading-in-the-us/4740/
- [2] Fortune Business Insights, HFT market: https://www.fortunebusinessinsights.com/high-frequency-trading-market-116209
- [3] The Business Research Company, HFT global report: https://www.thebusinessresearchcompany.com/report/high-frequency-trading-global-market-report
- [4] Global Growth Insights, HFT market: https://www.globalgrowthinsights.com/market-reports/high-frequency-trading-market-122655
- [5] DIResearch, HFT competitive landscape 2026: https://www.marketresearch.com/Deep-Insights-Research-Co-DIR-v4285/Global-High-Frequency-Trading-Competitive-43866807
- [6] Mordor Intelligence, algorithmic trading: https://www.mordorintelligence.com/industry-reports/algorithmic-trading-market
- [7] Roots Analysis, HFT server market: https://www.rootsanalysis.com/high-frequency-trading-server-market

**Firm results and revenue pool:**
- [8] Reuters via MarketScreener, Jane Street $39.6bn: https://www.marketscreener.com/news/jane-street-s-40-billion-trading-haul-tops-rivals-sources-say-ce7f59dfdf8ff52d
- [9] Bloomberg, Citadel Securities record $12.2bn: https://www.bloomberg.com/news/articles/2026-03-24/citadel-securities-nets-record-12-billion-trading-haul-in-2025
- [10] Hedgeweek (FT/Coalition Greenwich), $114bn non-bank pool: https://www.hedgeweek.com/non-bank-trading-firms-surge-as-jane-street-and-citadel-securities-drive-record-114bn-revenue-pool/
- [11] IBTimes, Jane Street 2026 YTD and July loss: https://www.ibtimes.co.uk/jane-street-surpasses-2025-revenue-despite-july-loss-1814942
- [12] Optiver 2025 results: https://www.optiver.com/news/optiver-reports-robust-financial-results-for-2025/
- [13] IMC 2025 annual report release: https://www.imc.com/hk/corporate-news/IMC-launches-2025-annual-report
- [14] Finance Magnates, XTX Markets 2025: https://www.financemagnates.com/forex/brokers/xtx-markets-revenue-rises-43-to-393-billion-in-2025/ ; City AM on XTX tax: https://www.cityam.com/alex-gerkos-xtx-paid-more-than-500m-in-corporation-tax-in-2025/
- [15] Finance Magnates, Virtu Q2 2026: https://www.financemagnates.com/forex/virtu-revenue-hits-119-billion-but-q2-profit-slips-as-costs-rise-30/
- [16] Flow Traders 4Q/FY2025: https://flowtraders.com/news/flow-traders-4q-fy-2025-results/
- [51] eFinancialCareers, Jane Street vs Citadel Securities pay and HRT AI spend: https://www.efinancialcareers.com/news/jane-street-versus-citadel-securities-pay
- Bloomberg, Jane Street/Citadel Q3 2025: https://www.bloomberg.com/news/articles/2025-12-01/jane-street-citadel-securities-trading-revenue-on-record-pace

**Market share and structure:**
- [17] Citadel Securities, 1H 2026 Market Structure & Flows: https://www.citadelsecurities.com/news-and-insights/global-market-intelligence/1h-2026-market-structure-flows/
- [18] IFRE, banks vs market makers: https://www.ifre.com/people-and-markets/2437820/goldman-sachs-takes-fight-to-marketmakers-in-anonymised-trading-push
- [19] Quant Enthusiasts (Substack), HFT explained: https://youngandcalculated.substack.com/p/high-frequency-trading-explained-632 (lower confidence)
- [28] IG, HFT explained / why it decreased: https://www.ig.com/uk/trading-strategies/high-frequency-trading-explained--why-has-it-decreased--181010
- [29] Wikipedia, High-frequency trading (historical figures, SEC 2009 analysis): https://en.wikipedia.org/wiki/High-frequency_trading
- [30] Federal Reserve FEDS Note, PTF activity in Treasury cash markets: https://www.federalreserve.gov/econres/notes/feds-notes/principal-trading-firm-activity-in-treasury-cash-markets-20200804.htm
- [31] US Treasury TBAC presentation, Aug 2026: https://home.treasury.gov/system/files/221/TBACCharge1Q32026.pdf
- [52] Markets Media, options market-maker exits: https://www.marketsmedia.com/?p=65640

**Regions and regulators:**
- [20] Business Standard, prop firms' share of Indian derivatives: https://www.business-standard.com/markets/news/f-o-volumes-hit-by-jan-street-ban-125070700907_1.html
- [21] Business Standard, F&O turnover after Jane Street ban: https://www.business-standard.com/markets/news/fo-turnover-dips-21-expiry-day-jane-street-ban-125071001169_1.html
- [22] NiftyTrader summary of SEBI FY26 study: https://www.niftytrader.in/markets/?p=30062
- [23] Kotak Neo, F&O volumes after SEBI ban: https://www.kotakneo.com/investing-guide/futures-and-options/jane-street-sebi-ban-f-and-o-volumes-drop/
- [24] Zerodha, NSE share of global contracts: https://zerodha.com/z-connect/?p=446610
- [25] Japan FSA, high-speed trading statistics (data to June 2026): https://www.fsa.go.jp/news/r8/sonota/20260930-2/HFT_en.pdf
- [26] Japan FSA, characterization of high-speed trading (2021): https://www.fsa.go.jp/frtc/english/seika/srhonbun/20210707_Characterization_of_high_speed_tradingEN.pdf
- [27] ESMA Economic Report 2014 (excerpt): https://es.slideshare.net/ThierryLabro/hft-42939182
- [48] Conventus Law, CSRC quant trading response: https://conventuslaw.com/report/china-quantitative-trading-fact-and-fiction-key-takeaways-of-an-informal-regulatory-response/

**US market structure and liquidity:**
- [32] Cboe, 2025 US Equities Year in Review: https://www.cboe.com/insights/posts/2025-u-s-equities-year-in-review
- [33] Cboe, round lot reform impact: https://www.cboe.com/insights/posts/the-impact-round-lot-reform-had-on-u-s-equities-market-quality
- [34] Liquidnet, Liquidity Landscape Q3 2026: https://www.liquidnet.com/expert-insights/liquidity-landscape-q3-us-2026
- [35] Liquidnet, Liquidity Landscape Q2 2026: https://www.liquidnet.com/expert-insights/iliquidity-landscape-us-edition-q2-2026-market-structure-outlook
- [36] Morrison Foerster, SEC Reg NMS rollback proposal (12 Jun 2026): https://www.mofo.com/pdf/resources/insights/260612-sec-proposes-landmark-rollback-of-core-regulation
- Cboe, April cash equities briefing: https://www.cboe.com/insights/posts/market-metrics-that-matter-u-s-cash-equities-april-volume-briefing

**Exchange and derivatives volumes:**
- [37] FIA, ETD volume December 2025: https://www.fia.org/fia/articles/etd-volume-december-2025
- [38] FIA, ETD volume October 2026: https://www.fia.org/fia/articles/etd-volume-october-2026
- [39] FIA, India crackdown hits options volume: https://www.fia.org/marketvoice/articles/global-etd-trading-fell-2025-india-crackdown-hits-options-volume
- [40] CME Group 2025 volumes: https://investor.cmegroup.com/node/54821
- [41] Cboe 2025 volume: https://ir.cboe.com/news/news-details/2026/Cboe-Global-Markets-Reports-Trading-Volume-for-December-and-Full-Year-2025/default.aspx
- [42] Cboe, State of the Options Industry 2025: https://www.cboe.com/insights/posts/the-state-of-the-options-industry-2025

**Quant funds:**
- [43] With Intelligence, Billion Dollar Club (end-2025): https://www.withintelligence.com/insights/billion-dollar-club-19-asset-growth-over-last-12-months/
- [44] With Intelligence, Billion Dollar Club H1 2025: https://www.withintelligence.com/insights/billion-dollar-club-h1-2025/
- [45] Rankiapro summary of P&I 2026 hedge fund ranking: https://rankiapro.com/en/insights/worlds-largest-hedge-funds/
- [46] Startup Fortune, China quant AUM: https://startupfortune.com/chinas-ai-driven-quant-funds-have-now-topped-474-billion-in-assets/ (low-medium confidence)
- [47] Crypto Briefing, China quant inflows: https://cryptobriefing.com/china-quant-funds-surge-investor-money/ (low-medium confidence)

**Crypto and prediction markets:**
- [49] The Defiant, Wintermute and prediction markets: https://thedefiant.io/news/markets/wintermute-starts-quoting-prediction-markets-as-event-contract-volume-tops-60b-in-2026
- [50] The Block, Jump Trading, Polymarket and Kalshi: https://www.theblock.co/news/deals/2026-02-09-jump-trading-to-serve-as-polymarket-and-kalshi-market-maker-in-exchange-for-stake-bloomberg-389086

---

*Disclaimer: This is a research compilation for informational purposes only; it is not investment advice. Figures are as reported by the cited sources and may be revised.*

