# Hedging Strategies

## What is Hedging?

**Hedging** is an investment strategy designed to reduce or offset the risk of adverse price movements in your portfolio. Think of it as insurance for your investments.

**Key concept:** Hedging typically costs money (premiums, reduced upside) in exchange for protection against losses.

---

## Why Hedge Your Portfolio?

### Reasons to Hedge

1. **Protect gains** - Lock in profits without selling
2. **Reduce volatility** - Smooth out portfolio swings
3. **Sleep better** - Peace of mind during uncertain markets
4. **Stay invested** - Avoid panic selling during downturns
5. **Tax efficiency** - Defer capital gains by hedging vs. selling

### When to Consider Hedging

- Before major economic events (Fed meetings, elections)
- When markets seem overextended
- When you have concentrated positions
- Approaching retirement or major expenses
- When you can't afford significant losses

---

## Hedging with Options

### Strategy 1: Protective Put (Portfolio Insurance)

The most straightforward hedging strategy.

**How it works:**
- Own shares (or an ETF)
- Buy put options on those shares

**Example:**
```
You own 100 shares of SPY at $450 ($45,000 position)
You buy 1 SPY $430 put expiring in 60 days for $5.00 ($500 cost)

Scenarios:
┌─────────────────┬───────────────┬────────────────────┐
│ SPY Price       │ Stock Value   │ Total Value        │
├─────────────────┼───────────────┼────────────────────┤
│ $500 (+11%)     │ $50,000       │ $49,500 (put = $0) │
│ $450 (flat)     │ $45,000       │ $44,500 (put = $0) │
│ $400 (-11%)     │ $40,000       │ $42,500 (put = $30)│
│ $350 (-22%)     │ $35,000       │ $42,500 (put = $80)│
└─────────────────┴───────────────┴────────────────────┘

Without the put, a drop to $350 = $10,000 loss (22%)
With the put, your max loss = $2,500 (5.5%)
```

**Pros:**
- Unlimited upside preserved
- Defined maximum loss
- Simple to implement

**Cons:**
- Costs money (premium)
- Protection expires (must renew)
- Reduces overall returns in flat/up markets

---

### Strategy 2: Collar (Reduced Cost Protection)

A collar combines a protective put with a covered call to reduce the cost.

**How it works:**
- Own shares
- Buy a put (protection)
- Sell a call (generates premium to offset put cost)

**Example:**
```
You own 100 shares of QQQ at $380 ($38,000 position)
You buy 1 QQQ $360 put for $4.00 (-$400)
You sell 1 QQQ $400 call for $3.50 (+$350)
Net cost: $50

Result:
- Downside protected below $360
- Upside capped at $400
- Near-zero cost hedge
```

**Payoff Diagram:**
```
Profit
  ^
  |           ___________  <- Capped at $400
  |          /
  |         /
  |________/               <- Protected below $360
  |
  +-------------------------> Stock Price
       $360    $380    $400
```

**Pros:**
- Low or zero cost
- Defined risk range

**Cons:**
- Upside is capped
- You may miss big rallies
- More complex to manage

---

### Strategy 3: Put Spreads (Cheaper Protection)

Buy a put and sell a lower-strike put to reduce cost.

**How it works:**
- Buy a put near current price
- Sell a put at a lower strike price

**Example:**
```
Stock at $100
Buy $95 put for $3.00 (-$300)
Sell $85 put for $1.00 (+$100)
Net cost: $200

Protection: Between $85 and $95
Max protection value: $10 - $2 = $8 per share ($800)
Below $85: No additional protection
```

**Pros:**
- Cheaper than outright puts
- Still provides meaningful protection

**Cons:**
- Protection has a floor (capped)
- Catastrophic drops aren't fully hedged

---

## Hedging with ETFs

### Strategy 4: Inverse ETFs

ETFs that go up when the market goes down.

**Common Inverse ETFs:**
| Ticker | Tracks Inverse Of | Leverage |
|--------|-------------------|----------|
| SH | S&P 500 | 1x |
| PSQ | Nasdaq-100 | 1x |
| RWM | Russell 2000 | 1x |
| SDS | S&P 500 | 2x |
| SQQQ | Nasdaq-100 | 3x |

**Example Allocation:**
```
Portfolio: $100,000 in stocks
Hedge: $10,000 in SH (10% allocation)

If market drops 10%:
- Stocks: -$10,000
- SH: +$1,000
- Net loss: -$9,000 (9% vs 10%)
```

**Pros:**
- Simple to buy (no options knowledge needed)
- Can be held in any account

**Cons:**
- Leveraged versions decay over time
- Not efficient for long-term hedging
- Daily rebalancing causes tracking errors

---

### Strategy 5: Bond ETF Allocation

Bonds often rise when stocks fall (flight to safety).

**Useful Bond ETFs for Hedging:**
| Ticker | Type | Volatility |
|--------|------|------------|
| TLT | Long-term Treasury | High (good hedge) |
| IEF | Intermediate Treasury | Medium |
| BND | Total Bond Market | Low |
| GOVT | Government Bonds | Low |

**Example:**
```
Aggressive Portfolio: 90% stocks / 10% bonds
Moderate Portfolio: 70% stocks / 30% bonds
Conservative Portfolio: 50% stocks / 50% bonds

In 2008 financial crisis:
- S&P 500: -37%
- Long-term Treasuries: +20%
```

**Pros:**
- Natural diversification
- Income generation
- No expiration or decay

**Cons:**
- Not a perfect hedge
- Bonds can fall too (rising rate environment)
- May lag in prolonged bull markets

---

### Strategy 6: Gold ETFs

Gold often acts as a safe haven during uncertainty.

**Gold ETFs:**
- **GLD** - SPDR Gold Trust (physical gold)
- **IAU** - iShares Gold Trust (lower expense)
- **GDX** - Gold miners (leveraged to gold price)

**Typical Allocation:** 5-10% of portfolio

**Pros:**
- Uncorrelated to stocks
- Inflation hedge
- Crisis protection

**Cons:**
- No income
- Can underperform for extended periods
- Storage costs embedded in ETF

---

## Practical Hedging Examples

### Example 1: Pre-Election Hedge

**Situation:** You're worried about market volatility around an election.

**Strategy:**
1. Buy SPY puts 5-10% out of the money
2. Choose expiration 1-2 weeks after the event
3. Size: Protect 30-50% of your portfolio

```
Portfolio: $100,000
Hedge: 2 SPY $410 puts (SPY at $440)
Cost: ~$1,000 (1% of portfolio)
Protection: ~$6,000 against a 10% drop
```

---

### Example 2: Concentrated Stock Position Hedge

**Situation:** You have $50,000 in a single stock from company stock options.

**Strategy:** Collar to protect without triggering taxes.

```
100 shares at $500 = $50,000

Buy $450 put for $15.00 (-$1,500)
Sell $550 call for $12.00 (+$1,200)
Net cost: $300

Result:
- Can't lose more than 10% + $300
- Can't gain more than 10% - $300
- No taxable event created
```

---

### Example 3: Retirement Portfolio Protection

**Situation:** Approaching retirement, can't afford a major drawdown.

**Strategy:** Increase bond allocation + rolling put protection.

```
Allocation shift:
- Reduce stocks from 80% to 60%
- Add 20% to intermediate bonds (IEF)
- Add 10% to short-term treasuries (SHV)
- Keep 10% in cash

Plus: Buy 3-month rolling puts on SPY
- 10% OTM puts, roll quarterly
- Cost: ~2-3% annually
```

---

## Cost of Hedging

### Typical Hedging Costs

| Strategy | Annual Cost | Protection Level |
|----------|-------------|------------------|
| Protective Puts (10% OTM) | 2-4% | Full below strike |
| Protective Puts (5% OTM) | 4-6% | Full below strike |
| Collar (zero-cost) | 0% | Capped upside |
| Put Spread | 1-2% | Partial |
| Inverse ETFs | Decay + drag | Imperfect |
| Bond Allocation | Opportunity cost | Partial |

### Rule of Thumb

**Hedging will reduce returns in up markets.** Only hedge what you can't afford to lose.

---

## When NOT to Hedge

1. **Long time horizon** - Young investors can ride out volatility
2. **Small positions** - Cost may not be worth it
3. **Already diversified** - Natural hedging through allocation
4. **High implied volatility** - Options are expensive
5. **Taxable accounts** - May trigger taxable events

---

## Building a Hedging Plan

### Step 1: Assess Your Risk

- What's your maximum acceptable loss?
- What's your time horizon?
- How concentrated is your portfolio?

### Step 2: Choose Your Strategy

| If You Want... | Consider... |
|----------------|-------------|
| Full protection | Protective puts |
| Low-cost protection | Collars or put spreads |
| Simple implementation | Inverse ETFs or bonds |
| Income while hedging | Covered calls |

### Step 3: Size Appropriately

- Don't over-hedge (costs add up)
- Don't under-hedge (false sense of security)
- Match hedge size to what you need to protect

### Step 4: Monitor and Adjust

- Roll options before expiration
- Rebalance ETF hedges periodically
- Remove hedges when no longer needed

---

## Key Takeaways

1. **Hedging is insurance, not a profit strategy**
2. **There's no free protection** - All hedges have costs
3. **Match the hedge to your risk** - Don't over-engineer
4. **Options are powerful but complex** - Understand before using
5. **Time your hedges** - Implement before volatility spikes
6. **Simple often beats complex** - Diversification is a form of hedging

---

## Quick Decision Framework

```
Should I Hedge?
│
├── Can I afford to lose 30-50%?
│   ├── Yes → Maybe skip hedging, stay diversified
│   └── No → Consider hedging
│
├── Is my portfolio concentrated?
│   ├── Yes → Definitely consider hedging
│   └── No → Diversification may be sufficient
│
├── Are options expensive (high VIX)?
│   ├── Yes → Use collars or bond allocation
│   └── No → Puts are reasonably priced
│
└── What's my time horizon?
    ├── < 5 years → Hedging is prudent
    └── > 10 years → Focus on allocation instead
```

---

**Previous:** [Options Trading Basics](02-options-basics.md)
**Back to:** [Home](../README.md)
