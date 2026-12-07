# 6. Equities and Derivatives

[Back to contents](../README.md)

## Summary
- Equities are shares of ownership in a company.
- Derivatives are contracts where value is derived from underlying assets.

### Forward Contracts
- An agreement between two parties given a forward price $K$ and maturity $T$, where the seller will sell $N$ shares for $K$ at time $T$ to the buyer, who commits to buy $N$ shares for $K$ at time $T$.
- Fair forward price: $F_T = \frac{S_0}{D(T)}$ where $S_0$ is the spot price and $D(T)$ is the discount factor to time $T$.
- Payoff for buyer: $\text{Payoff}(S_T) = N(S_T-K)$ where $S_T$ is the price at expiration.
- Payoff for seller: $\text{Payoff}(S_T) = N(K-S_T).$

### Options
- A derivative contract that gives the buyer the right, but not the obligation (unlike a forward contract), to buy $N$ shares of a specified asset for a specific strike price $K$ at a future time $T$, known as the expiry.

#### Call Options
- Gives the owner the right to buy the asset at the strike price.
- If $S_T < K$, the owner buys at the market price.
- If $S_T > K$, the owner uses the option contract and buys at the strike price.
- Payoff: $(S_T-K)^+ =$
  
| Condition | Payoff |
|---|---|
| $S_T-K \leq 0$ | $0$ |
| $S_T-K > 0$ | $S_T-K$ |

#### Put Options
- Gives the owner the right to sell the asset at the strike price.
- If $S_T < K$, the owner uses the option contract and sells for the strike price.
- If $S_T > K$, the owner sells for the market price.
- Payoff: $(K-S_T)^+ =$

| Condition | Payoff |
|---|---|
| $K-S_T \leq 0$ | $0$ |
| $K-S_T > 0$ | $K-S_T$ |

### Model-Independent Pricing
- $C(K,T)$ is the price of a call option with strike price $K$ at time $T$.
- $P(K,T)$ is the price of a put option with strike price $K$ at time $T$.
- Call-Put Parity: $C(K,T)-P(K,T)=S_0-D(T)K.$

### American and European Options
- **American Option:** Contract that gives the owner the right to buy (call) or sell (put) the asset at the strike price $K$ at expiry $T$ or before.
  - Never optimal to early exercise an American call option.
- **European Option:** Contract that gives the owner the right to buy (call) or sell (put) the asset at the strike price $K$ at expiry $T$.
  
## My Example

A share currently has a spot price of £100. The annual interest rate is 5% with quarterly compounding. Find the fair forward price for a contract with maturity of 6 months.

$$
F_T = \frac{S_0}{D(T)} = 100\left(1+\frac{0.05}{4}\right)^2 = £102.52.
$$
  
## Solved exercises

### Exercise 6.3
Write down an expression of ‘put-call parity’ if interest is continuously-compounded.

$$
C(K,T)-P(K,T)=S(0)-D(T)K
$$

given $D(T)=e^{-rT}$

$$
C(K,T)-P(K,T)=S(0)-Ke^{-rT}
$$

### Exercise 6.4
Suppose that a stock is currently trading at £12, and that the current prices for European call and put options on a stock with maturity $T=10$ and strike $K=30$ are equal to £12.5 and £14.5 respectively. Assuming that interest is continuously-compounded, use put-call parity to deduce the current interest rate.

$$
C(30,10)-P(30,10)=12-D(10)30
$$

$$
12.5-14.5=12-30e^{-10r}
$$

$$
-2=12-30e^{-10r}
$$

$$
-14=-30e^{-10r}
$$

$$
0.467=e^{-10r}
$$

$$
-0.769=-10r
$$

$$
r=0.0762=7.62\\%.
$$

## Spreadsheet

[06-Equities-Derivatives.xlsx](../spreadsheets/06-Equities-Derivatives.xlsx): This spreadsheet calculates and compares the payoffs and profits of call and put options across different possible share prices at expiry. The user can enter the current share price, strike price, call and put option premiums, and number of shares. They can also adjust the possible share prices at expiry to explore different scenarios. The spreadsheet automatically calculates the payoff and profit for each option at every specified expiry price and displays the results in a chart. 

