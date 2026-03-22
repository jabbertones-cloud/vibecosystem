# LMSR Prediction Markets — Pricing, Impact, and Sizing

## Overview

This skill covers the mathematics and implementation of Logarithmic Market Scoring Rule (LMSR) pricing for prediction markets like Polymarket. It provides deterministic pricing models, pre-trade impact simulation, and impact-adjusted position sizing.

## 1. LMSR Cost Function

The cost function determines the total market maker liability for any state:

```
C(q) = b × ln(Σ e^(qi/b))
```

Where:
- `q` = vector of outstanding shares per outcome [q_yes, q_no]
- `b` = liquidity parameter (higher = deeper book, less impact)
- The cost to buy shares = C(q_after) - C(q_before)

**Key properties:**
- Path-independent: buying 100 shares at once costs the same as 50+50
- Convex: bigger orders get worse average fills
- Complete: prices always sum to 1.0

### Implementation

```typescript
function lmsrCost(quantities: number[], b: number): number {
  const maxQ = Math.max(...quantities);
  const sumExp = quantities.reduce((sum, qi) => sum + Math.exp((qi - maxQ) / b), 0);
  return b * (Math.log(sumExp) + maxQ / b);
}
```

The `maxQ` subtraction prevents numerical overflow for large quantities.

## 2. Price Derivation (Softmax)

Marginal price for outcome i:

```
p_i = e^(qi/b) / Σ e^(qj/b)
```

This is exactly the softmax function. For a binary market:
- Equal quantities → 50/50 pricing
- Higher q_yes → YES price > 0.50

```typescript
function lmsrPrices(quantities: number[], b: number): number[] {
  const maxQ = Math.max(...quantities);
  const exps = quantities.map(qi => Math.exp((qi - maxQ) / b));
  const sumExp = exps.reduce((a, c) => a + c, 0);
  return exps.map(e => e / sumExp);
}
```

**Invariant:** Prices MUST sum to 1.0. If they don't, your math is wrong.

## 3. Liquidity Parameter (b) Estimation

Polymarket's CLOB is layered on top of LMSR, so `b` isn't directly exposed. Estimate from observable data:

```
b ≈ liquidity_usd / 2
```

Adjustments:
- Tight spread (<1%) → b × 1.5
- Wide spread (>5%) → b × 0.6  
- High volume (>$100K/24h) → b × 1.2
- Floor: b ≥ 100 (minimum for any tradeable market)

To recover quantities from observed prices:
```
qi = b × (ln(pi) - ln(p0))  // normalize to q[0] = 0
```

## 4. Price Impact Simulator

**ALWAYS simulate impact before sizing.** Naive market orders destroy edge.

```typescript
function simulatePriceImpact(quantities, b, outcomeIndex, shares) {
  const startPrice = lmsrPrice(quantities, b, outcomeIndex);
  const totalCost = lmsrBuyCost(quantities, b, outcomeIndex, shares);
  const averageFillPrice = totalCost / shares;
  
  // New state after purchase
  const newQ = [...quantities];
  newQ[outcomeIndex] += shares;
  const finalPrice = lmsrPrice(newQ, b, outcomeIndex);
  
  return { startPrice, averageFillPrice, finalPrice, totalCost, slippage, impact };
}
```

**Key insight:** The average fill price is always between start and final price. For large orders in thin markets, the gap is enormous.

### Example Impact Table (b=500, starting at 50/50):

| Shares | Avg Fill | Final Price | Slippage |
|--------|----------|-------------|----------|
| 10     | 0.505    | 0.510       | 1.0%     |
| 100    | 0.525    | 0.550       | 5.0%     |
| 500    | 0.612    | 0.731       | 22.4%    |
| 1000   | 0.693    | 0.881       | 38.6%    |

## 5. The 80% Fill Cutoff Rule

**Stop buying when average fill price > 80% of your estimated true probability.**

If you think P(YES) = 0.70, stop buying when avg fill > 0.56 (0.70 × 0.80).

This prevents the common prediction market mistake: you have a 20% edge but dump so much capital that your average fill eats 15% of it.

```typescript
function findMaxViableShares(quantities, b, outcomeIndex, trueProbability, maxFillFraction = 0.80) {
  const cutoffPrice = trueProbability * maxFillFraction;
  // Binary search for max shares where avgFill <= cutoffPrice
  // Returns { maxShares, impact }
}
```

## 6. Impact-Adjusted Kelly Sizing

Standard prediction market Kelly:
```
f* = (P_true - P_market) / (1 - P_market)
```

Apply quarter-Kelly (0.25×) for safety, then cap at impact-adjusted maximum:

```
1. Raw Kelly: f* = edge / (1 - marketPrice)
2. Quarter-Kelly: f* × 0.25
3. Position cap: min(8% of bankroll, Kelly size)
4. Impact cap: min(Kelly size, max_cost_at_80%_cutoff)
5. Final size = min(steps 2, 3, 4) × bankroll
```

If the impact cap binds, it means the market is too thin for your desired size. Either reduce size or wait for more liquidity.

## 7. Signal Layer — Divergence Detection

Generate signals by comparing external probability models against LMSR prices:

```
edge = P_external - P_lmsr
direction = edge > 0 ? BUY_YES : BUY_NO
confidence = sigmoid(10 × (|edge| - 0.05))
```

Confidence scale:
- 5% edge → 0.50 confidence
- 10% edge → 0.73 confidence  
- 15% edge → 0.88 confidence
- 20%+ edge → 0.95+ confidence

**Minimum edge threshold:** 5% (below this, transaction costs eat the edge)

## 8. Batch Market Scanner

Scan all active Polymarket markets against your probability model:

```typescript
function scanMarketsForEdge(markets, externalProbabilities, bankroll, minEdgePct = 0.05) {
  // For each market: estimate b, compute LMSR price, compare to external model
  // Filter out NO_EDGE markets
  // Sort by absolute divergence descending
  // Return ranked signals with optimal sizes
}
```

## 9. Integration with Execution Strategies

Based on impact analysis, select execution strategy:

| Book Depth | Strategy | Description |
|-----------|----------|-------------|
| Deep (>$50K) | SIMPLE | Single limit order at target price |
| Medium ($10-50K) | TWAP | Split across 5-10 intervals |
| Shallow ($5-10K) | ICEBERG | Show 20% of total size |
| Thin (<$5K) | ADAPTIVE | Adjust based on real-time fill rate |

## 10. Safety Checklist

Before every trade:
- [ ] Prices sum to 1.0 (complete market check)
- [ ] Edge > minimum threshold (5%)
- [ ] Impact simulated for target size
- [ ] Average fill < 80% × true probability
- [ ] Kelly fraction < 8% of bankroll
- [ ] VPIN below halt threshold (0.88)
- [ ] No cascade detected (Hawkes branching ratio < 0.7)

## References

- Hanson, R. (2003). "Combinatorial Information Market Design"
- Othman, A. et al. (2013). "A Practical Liquidity-Sensitive Automated Market Maker"
- Polymarket LMSR implementation (observed via Gamma API + CLOB)
