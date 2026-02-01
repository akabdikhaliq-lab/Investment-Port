# Options Trading Basics

## What are Options?

An **option** is a contract that gives you the right, but not the obligation, to buy or sell an underlying asset at a specific price (strike price) before or on a specific date (expiration date).

**Key distinction:** Unlike stocks, options are *derivatives* - their value is derived from an underlying asset.

---

## The Two Types of Options

### Call Options

A **call option** gives you the right to **BUY** the underlying asset at the strike price.

**You buy calls when you're bullish** (expect the price to go up).

```
Example:
- Stock XYZ is trading at $100
- You buy a $105 call option expiring in 30 days for $2.00
- If XYZ rises to $115, your option is worth at least $10 ($115 - $105)
- Your profit: $10 - $2 = $8 per share (400% return)
- If XYZ stays below $105, your option expires worthless (-$2 loss)
```

### Put Options

A **put option** gives you the right to **SELL** the underlying asset at the strike price.

**You buy puts when you're bearish** (expect the price to go down) or want to protect your holdings.

```
Example:
- Stock XYZ is trading at $100
- You buy a $95 put option expiring in 30 days for $2.00
- If XYZ drops to $80, your option is worth at least $15 ($95 - $80)
- Your profit: $15 - $2 = $13 per share (650% return)
- If XYZ stays above $95, your option expires worthless (-$2 loss)
```

---

## Essential Options Terminology

| Term | Definition |
|------|------------|
| **Premium** | The price you pay to buy an option |
| **Strike Price** | The price at which you can buy/sell the underlying |
| **Expiration Date** | The date the option contract ends |
| **Underlying** | The asset the option is based on (stock, ETF, index) |
| **Contract** | One options contract = 100 shares of the underlying |
| **Exercise** | Using your right to buy/sell at the strike price |
| **Assignment** | Being obligated to fulfill the other side of the contract |

### In the Money (ITM), At the Money (ATM), Out of the Money (OTM)

**For Calls:**
- **ITM**: Stock price > Strike price (has intrinsic value)
- **ATM**: Stock price ≈ Strike price
- **OTM**: Stock price < Strike price (no intrinsic value)

**For Puts:**
- **ITM**: Stock price < Strike price (has intrinsic value)
- **ATM**: Stock price ≈ Strike price
- **OTM**: Stock price > Strike price (no intrinsic value)

---

## Components of an Option's Price

The option premium is made up of:

### 1. Intrinsic Value
The real, tangible value if exercised today.

```
Call Intrinsic Value = Stock Price - Strike Price (if positive)
Put Intrinsic Value = Strike Price - Stock Price (if positive)
```

### 2. Extrinsic Value (Time Value)
The "hope" value based on time remaining and volatility.

```
Extrinsic Value = Option Premium - Intrinsic Value
```

**Key insight:** Extrinsic value decays as expiration approaches (theta decay).

---

## The Greeks

The "Greeks" measure how an option's price changes based on various factors.

| Greek | What It Measures | Range |
|-------|-----------------|-------|
| **Delta (Δ)** | Price change per $1 move in stock | 0 to 1 (calls), 0 to -1 (puts) |
| **Gamma (Γ)** | Rate of change of delta | Highest for ATM options |
| **Theta (Θ)** | Daily time decay | Usually negative (loses value) |
| **Vega (ν)** | Sensitivity to volatility | Higher when more time remains |
| **Rho (ρ)** | Sensitivity to interest rates | Usually minor impact |

### Practical Use of Delta

- **Delta 0.50**: Option moves $0.50 for every $1 stock move
- **Delta 0.80**: Option moves $0.80 for every $1 stock move (deep ITM)
- **Delta 0.20**: Option moves $0.20 for every $1 stock move (far OTM)

Delta also approximates the probability of expiring ITM:
- Delta 0.30 ≈ 30% chance of expiring in the money

---

## Reading an Options Chain

An options chain shows all available options for a stock:

```
AAPL Stock Price: $150.00
Expiration: 30 days

CALLS                                    PUTS
Bid    Ask    Strike    Bid    Ask
$12.50 $12.70   $140    $2.30  $2.50
$7.80  $8.00    $145    $3.50  $3.70
$4.20  $4.40    $150    $5.00  $5.20   ← ATM
$2.00  $2.20    $155    $7.50  $7.70
$0.80  $0.95    $160    $11.00 $11.20
```

**How to read it:**
- The $150 call costs $4.40 to buy (ask price)
- The $145 put costs $3.70 to buy (ask price)
- Strike prices are in the middle column

---

## Buying vs. Selling Options

### Buying Options (Long)
- Pay premium upfront
- Limited risk (can only lose premium)
- Unlimited profit potential (calls) or large profit potential (puts)
- Time decay works against you

### Selling Options (Short)
- Receive premium upfront
- Potentially unlimited risk (naked calls) or large risk (puts)
- Limited profit potential (keep the premium)
- Time decay works in your favor

**Important:** Selling options requires higher account approval levels and margin.

---

## Basic Options Strategies

### 1. Long Call (Bullish)
- **Buy a call option**
- Max loss: Premium paid
- Max gain: Unlimited
- Use when: You expect the stock to rise significantly

### 2. Long Put (Bearish)
- **Buy a put option**
- Max loss: Premium paid
- Max gain: Strike price - premium (if stock goes to $0)
- Use when: You expect the stock to fall significantly

### 3. Covered Call (Neutral to Slightly Bullish)
- **Own 100 shares + Sell a call option**
- Max loss: Stock price - premium received
- Max gain: Strike price - purchase price + premium
- Use when: You're willing to sell shares at the strike price

### 4. Protective Put (Hedging)
- **Own 100 shares + Buy a put option**
- Max loss: Limited by the put strike
- Max gain: Unlimited upside (minus put cost)
- Use when: You want to protect against downside

### 5. Cash-Secured Put (Neutral to Bullish)
- **Sell a put option with cash to cover assignment**
- Max loss: Strike price - premium (if stock goes to $0)
- Max gain: Premium received
- Use when: You're willing to buy shares at the strike price

---

## Options on ETFs

Options are available on major ETFs, making them useful for:

- **Portfolio hedging** (buy SPY puts to protect stock holdings)
- **Income generation** (sell covered calls on ETF positions)
- **Speculation** (trade market direction with SPY, QQQ options)

**Popular ETFs with Active Options Markets:**
| ETF | Tracks | Why Trade Options |
|-----|--------|-------------------|
| SPY | S&P 500 | Most liquid options market |
| QQQ | Nasdaq-100 | Tech-heavy exposure |
| IWM | Russell 2000 | Small-cap exposure |
| EEM | Emerging Markets | International exposure |
| GLD | Gold | Commodity exposure |
| TLT | Long-term Treasuries | Interest rate plays |

---

## Key Risks of Options Trading

1. **Time decay** - Options lose value every day
2. **Total loss** - You can lose 100% of your investment
3. **Complexity** - Many variables affect pricing
4. **Liquidity** - Some options have wide bid-ask spreads
5. **Assignment risk** - Short options can be exercised early
6. **Leverage** - Amplifies both gains and losses

---

## Tips for Beginners

1. **Start with paper trading** - Practice without real money
2. **Start small** - Trade 1-2 contracts maximum initially
3. **Focus on liquid options** - Trade popular stocks/ETFs
4. **Avoid expiration week** - Volatility and decay accelerate
5. **Define your risk** - Know your max loss before entering
6. **Don't sell naked options** - Unlimited risk is dangerous
7. **Understand assignment** - Be prepared to own shares or deliver

---

## Quick Reference Card

```
BULLISH STRATEGIES          BEARISH STRATEGIES
─────────────────          ──────────────────
Long Call                   Long Put
Bull Call Spread            Bear Put Spread
Cash-Secured Put            Covered Put
Covered Call*

* Covered calls are neutral to slightly bullish

HEDGING STRATEGIES
──────────────────
Protective Put (own stock + buy put)
Collar (own stock + buy put + sell call)
```

---

**Previous:** [ETF Fundamentals](01-etf-fundamentals.md)
**Next:** [Hedging Strategies](03-hedging-strategies.md)
