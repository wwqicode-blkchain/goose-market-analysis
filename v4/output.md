$ v4 goose run --recipe ./btc_market_analysis.yaml
Loading recipe: BTC Quick Market Check
Description: Retrieve the latest on-chain BTC trade data and L2 order book data, analyze the BTC market conditions, market sentiment, and expected future trends, and provide trading recommendations.

starting session | provider: tetrate model: claude-haiku-4-5
    session id: 20260104_2
    working directory: /Users/wenqi/AI/goose/recipes/crypto-market/v4
I'll perform a comprehensive market analysis on BTC for today. Let me gather the necessary data.
─── get_BTC_OHLC_from_coingecko | mcp-hyperliquid ──────────────────────────
days: 1


─── get_hyperliquid_l2book | mcp-hyperliquid ──────────────────────────
coin: BTC


─── get_hyperliquid_trade | mcp-hyperliquid ──────────────────────────
coin: BTC

Now let me fetch the OHLC data for longer timeframe context:
─── get_BTC_OHLC_from_coingecko | mcp-hyperliquid ──────────────────────────
days: 7

Excellent. Now I have sufficient data to perform a comprehensive analysis. Let me break this down systematically.

---

## BTC Market Analysis – January 4, 2026

### 1. Market Context

**Current Price Level:** ~$91,331 (Hyperliquid data as of 17:34 UTC)

**Market Regime:** BTC is in a **strong uptrend** within a narrow consolidation band. The asset has recovered from a multi-day pullback (low of $86,818 on Dec 29) and is now testing highs near the recent peak of $91,658 (Jan 3). The market is in a **risk-on bias** with sustained buying pressure, though price is consolidating before potentially breaking higher.

**Key Context:**
- 7-day rally from $87,276 (Dec 31) to $91,427 (Jan 2) = **+4.7%**
- Pullback to test support, then recovery back to resistance
- Current tight range suggests indecision or accumulation before breakout

---

### 2. Multi-Timeframe Technical Analysis

#### **Weekly (7D OHLCV)**
- **Structure:** Higher lows established; recent high at $91,658 (Jan 3) is the resistance zone
- **Trend:** Impulsive rally from $86,818 to $91,658 = **+5.5% in 5 days**
- **Momentum:** Sustained; each daily candle showing recovery after minor pullbacks
- **Key Level:** $91,400–$91,658 is the immediate supply zone
- **Support:** $90,609 (Jan 1 close), $89,894 (Dec 30), $88,979 (Dec 28)

#### **Daily (Latest Candle)**
- **Jan 4 (in progress):** Open $91,204 → Currently trading $91,331
- **Behavior:** Consolidating near resistance; small body candles suggest indecision or accumulation
- **Volume Profile:** Trades at Hyperliquid are clustered around $91,325–$91,331 with multiple micro-fills
- **Pattern:** After strong rally, price is coiling—typical before breakout or reversal test

#### **Intraday (Minutes/Seconds from Trade Data)**
- **Activity:** All trades captured in the 3-second window show:
  - Heavy buying activity (Buy side dominant in early timestamps)
  - Sellers stepping in (Ask side trades at $91,330)
  - Price range: $91,325–$91,331 (micro-volatility)
- **Implication:** Market participants are trading small, likely waiting for a clear directional bias

---

### 3. Volume & Liquidity Analysis

**Trade Frequency & Size (from last 3s capture):**
- **Buy-side volume:** Majority of early trades (sz: 0.00013–0.05494 BTC per trade)
- **Largest single trade:** 0.23642 BTC on the ask side at $91,330 (Jan 3, 17:34:36 UTC)
- **Liquidity:** Hyperliquid shows active bidding and asking; no major gaps evident

**Inference:**
- Micro-volume trading (0.0001–0.1 BTC) suggests retail or algorithmic participation
- **No significant volume surge** into resistance—suggests market is testing rather than breaking
- This is **NOT a high-volume breakout**; more consistent with accumulation or consolidation

**Volume Divergence:** The 7-day rally from $87,276 to $91,427 occurred without visible spike data, implying steady accumulation rather than panic buying.

---

### 4. Derivatives & Positioning

**Data Limitation:** I do not have access to funding rates, open interest, or liquidation cluster data from Hyperliquid.

**What I can infer from price action:**
- The lack of violent reversals suggests leverage is **not extreme**
- Consolidation near resistance (not breaking through) suggests some **short covering or profit-taking** at highs
- The recovery pattern (lower low at $86,818 → higher low at $87,276 → retest of highs) is **healthy** and suggests longs are still in control

---

### 5. Key Levels & Market Structure

| Level | Type | Significance |
|-------|------|--------------|
| **$91,658** | Resistance (local high) | Jan 3 peak; supply zone |
| **$91,400–$91,500** | Resistance (extended) | Intermediate supply; breakout target above $91,658 |
| **$91,200** | Support | Jan 2 open; daily consolidation floor |
| **$90,609** | Major Support | Jan 1 close; swing point |
| **$89,894** | Secondary Support | Dec 30 close; prior pullback low |
| **$88,979** | Major Support | Dec 28 high; structural support |

**Structure Interpretation:**
- Price is testing the **upper Bollinger band** of the 5-day rally
- No clear **break above** $91,658 yet = **rejection at resistance**
- However, the **higher low** at $87,276 (vs. prior low at $86,818) indicates buyers are protecting
- This is a **retest-and-accumulation pattern**, not a breakdown

---

### 6. Scenario Analysis

#### **Scenario A: Bullish Continuation (Probability: 50%)**

**Trigger:**
- Price breaks above $91,658 with volume expansion (>0.1 BTC per trade cluster)
- Closes above $91,700 on daily timeframe

**Expected Behavior:**
- Target: $92,500–$93,000 (extension of 5-day rally structure)
- Path: $91,658 → $92,000 → $92,500 (measured move)
- Timeframe: 1–3 days to first target

**Invalidation:**
- Daily close below $90,609 (breaks the higher lows pattern)
- Sharp reversal on high volume breaking below $90,000

---

#### **Scenario B: Bearish Pullback (Probability: 35%)**

**Trigger:**
- Rejection at $91,658; unable to close above for 2+ days
- Breakdown below $91,200 on daily close

**Expected Behavior:**
- Retest of $90,609 (likely next support)
- If that breaks, target $89,894 (Dec 30 support)
- Could cascade to $88,979 if momentum breaks
- Timeframe: 2–5 days

**Invalidation:**
- Failed breakdown; bullish reversal back above $91,400 (indicates accumulation)
- Daily close back above $91,658 (invalidates the rejection)

---

#### **Scenario C: Sideways Accumulation (Probability: 15%)**

**Trigger:**
- Price oscillates $91,000–$91,658 for 3+ days
- No directional breakout; consolidation pattern

**Expected Behavior:**
- Range-bound trading; volatility contraction
- Eventual breakout (up or down) when price compresses sufficiently
- Risk of false breaks before true direction emerges

**Invalidation:**
- Price breaks >5% in either direction with sustained volume

---

### 7. Trade Plans (Conditional, Not Advice)

These are **hypothetical scenarios**. I do NOT execute trades and this is NOT financial advice.

---

#### **Plan A: Long on Breakout (Bullish Bet)**

**Setup:**
- **Entry Condition:** Close above $91,658 on daily timeframe, with volume confirmation (>0.1 BTC trades)
- **Stop Loss:** Daily close below $91,200 (invalidates the higher-lows pattern)
- **First Target:** $91,900–$92,000 (0.4% move)
- **Extended Target:** $92,500 (1.3% move)
- **Risk-Reward:** 1:2 to 1:3 (stop ~460 pips, target 900–1,200 pips)

**Rationale:**
- Break above $91,658 confirms resistance rejection was temporary
- Higher lows pattern is intact
- Measured move suggests $1,000+ upside to $92,500

---

#### **Plan B: Short on Rejection (Bearish Bet)**

**Setup:**
- **Entry Condition:** Failure to close above $91,658 for 2 consecutive days + breakdown below $91,400
- **Stop Loss:** Daily close above $91,700 (invalidates the rejection)
- **First Target:** $90,609 (1.2% move)
- **Extended Target:** $89,894 (1.9% move)
- **Risk-Reward:** 1:1.5 to 1:2

**Rationale:**
- Double resistance rejection signals weakening demand
- Pullback to $90,609 tests the prior swing high
- If that breaks, structural downside increases

---

#### **Plan C: Range Trade (Neutral Bet)**

**Setup:**
- **Buy at:** $91,000–$91,100
- **Sell at:** $91,600–$91,650
- **Stop Loss:** Close below $90,500 or above $91,850
- **Target:** 0.5–0.8% per cycle

**Rationale:**
- If price remains in $91,000–$91,658 band for 2+ more days
- High-probability range trades with tight stops
- Requires active monitoring; not a set-and-forget approach

---

### 8. Risk Factors & Invalidations

| Risk | Impact | Likelihood |
|------|--------|-----------|
| **Macro catalyst** (Fed policy, geopolitical event) | Violent breakout in either direction | Medium |
| **Liquidation cascade** | If shorts get flushed at $92,000+, or longs at $90,500- | Medium |
| **Funding rate spike** | Would indicate over-leverage; risk of reversal | Low-Medium |
| **Regulatory news** | Could trigger sharp selloff or buying | Medium |
| **Data quality** | Hyperliquid snapshot is only 3 seconds; may miss important moves | Low |

**Situations Where Analysis Fails:**
- If a black-swan event occurs (e.g., major exchange hack, regulatory ban) → all levels invalidated
- If whales accumulate/distribute off-exchange → price action may not reflect true intent
- If funding rates show extreme leverage → reversal risk is elevated (data not provided)

---

### 9. Summary in Plain Language

**Current Situation:**
Bitcoin is at $91,331 after a strong rally from $87,276 over the past 3 days. Price is now testing a resistance level near $91,658 but has not broken through yet. The market is in a holding pattern—buyers and sellers are both present, but no one is clearly in control right now.

**What Could Happen:**
1. **If buyers win** (more likely, 50%): Price breaks above $91,658 and could go to $92,500+ in the next few days.
2. **If sellers win** (less likely, 35%): Price falls back to $90,609 or lower, undoing some of the recent gains.
3. **If neither wins** (least likely, 15%): Price stays choppy between $91,000–$91,658 for several more days until a clear direction emerges.

**For a Trader:**
- **If bullish:** Wait for a close above $91,658, then buy with a stop below $91,200.
- **If bearish:** Wait for a breakdown below $91,400, then short with a stop above $91,700.
- **If unsure:** Trade small ranges between $91,000–$91,650 until direction is clear.

**Key Watch Point:**
The next 24–48 hours will determine direction. If price stays stuck at $91,300–$91,400, that tells us the market is not confident about going higher right now. A clear close above $91,700 or below $91,000 would signal the next move.

---

**Confidence Level:** **Moderate-to-High** for the structural setup (higher lows, range-bound consolidation). **Low-to-Moderate** for exact price targets due to limited derivatives data and 3-second trade snapshot limitations.