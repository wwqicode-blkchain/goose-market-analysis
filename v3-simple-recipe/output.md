$ goose run --recipe ./btc_market_analysis.yaml

Loading recipe: BTC Quick Market Check
Description: Retrieve the latest on-chain BTC trade data and L2 order book data, analyze the BTC market conditions, market sentiment, and expected future trends, and provide trading recommendations.

starting session | provider: tetrate model: claude-haiku-4-5
    session id: 20251230_1
    working directory: /Users/wenqi/AI/goose/recipes/crypto-market/v3
I'll collect real-time BTC market data from Hyperliquid and provide you with a quick market analysis.
─── get_hyperliquid_l2book | mcp-hyperliquid ──────────────────────────
coin: BTC


─── get_hyperliquid_trade | mcp-hyperliquid ──────────────────────────
coin: BTC

## 📊 BTC Market Snapshot - Quick Analysis

**Current Price Range:** $87,945 - $87,953

### 📈 Market Pressure Analysis

| Metric | Status |
|--------|--------|
| **Buy/Sell Ratio** | BEARISH ⬇️ |
| **Dominant Side** | Selling (Ask trades) |
| **Volume Distribution** | Sellers pushing harder (~0.54 BTC) vs Buyers (~0.01 BTC) |

### 🎯 Key Levels
- **Resistance:** $87,953
- **Support:** $87,945
- **Spread:** ~$8 (Tight)

### 📊 Trade Pattern Insights
- **Heavy ask volume** around $87,945-$87,948 indicates sellers are trying to break support
- **Buyer attempts** at $87,946 but being overwhelmed
- **Large seller block:** ~0.1388 BTC dumped at $87,945 (latest)
- **Consistent resistance:** Multiple attempts to push higher blocked near $87,953

### 🎲 Sentiment Indicator

🔴 **BEARISH**
- Sustained selling pressure
- Support being tested aggressively
- Low buying depth

### 📍 1-4 Hour Outlook

**Likely price action:** **DOWN to $87,800-$87,900**

**Reasoning:**
- Sellers dominating orderflow (5:1 ratio)
- Support at $87,945 appears vulnerable with large volume blocks below it
- No strong buyer support visible
- Momentum favors downside break

**Action:** Watch for a break below $87,940 → expect acceleration to $87,800 range. Resistance holds if buyers step in above $87,950.