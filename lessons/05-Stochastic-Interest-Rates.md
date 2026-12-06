# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary
- **Stochastic Interest Rates:**
  - Future interest rates are modelled using random variables due to uncertainty, rather than fixed rates.
  - **Forward Rate Agreements (FRA):**
    - **Spot Rates ($s_T$):** A spot rate is a rate for future time $T$ with discount factor
    $$D(T) = \frac{1}{(1+s_T)^T}.$$
    - **FRA:** A type of contract that locks in an interest rate in the future.
      - Counterparty 1 pays $P$ at time $t_1$ to Counterparty 2.
      - Counterparty 2 pays $P(1+f_{t_1,t_2})^{t_2-t_1}$ at time $t_2$ to Counterparty 1.
      - Here, $f_{t_1,t_2}$ is the forward rate agreed upon by both counterparties in the contract.
      - Fair Forward Rate: For spot rates at times $t_1$ and $t_2$, the fair forward rate is
    $$(1+f_{t_1,t_2})^{t_2-t_1} = \frac{(1+s_{t_2})^{t_2}}{(1+s_{t_1})^{t_1}}.$$
      - In a FRA Market risk is removed for the company and falls on the bank.
  - **Stochastic Rates & Random Variables:**
    - **Continuously Compounded Rates:**
      - A deposit $P$ grows to $Pe^{R\Delta T}$ where $t$ is the future time and $R(t,t+\Delta T)$ is the continuously compounded rate valid at time $t$ for maturity $t+\Delta T$.
      - The random variable $R(t,t+\Delta T)$ is modelled using the normal distribution $R(t,t+\Delta T)\sim N(\mu,\sigma^2)$ where $\mu$ is the expected interest rate and $\sigma$ is the standard deviation.
    - **Lognormal Distribution:**
      - The exponential of a normal random variable.
      - $X\sim LogNormal(\mu,\sigma^2)$ means $X=\exp(Y)$, with $Y\sim N(\mu,\sigma^2)$.
      - Expectation and variance of a lognormal random variable are:
    $$E(X)=\exp\left(\mu+\frac{\sigma^2}{2}\right),$$
    $$Var(X)=e^{2\mu+\sigma^2}(e^{\sigma^2}-1).$$
    - **Rolling Deposits:**
      - Depositing money for a sequence of 1-year periods where one reinvests the money at the end of each year until time $n$.
      - We know the interest rate for year 1, but assume the following unknown rates are normal, independent, and identically distributed.
      - Given these assumptions, the cash $P$ at time $n$ is $P_n=Pe^{R_1}e^{R_2+\cdots+R_n}$ where $R_1$ is the interest rate for the first year and $R_2,\ldots,R_n$ are future unknown rates modelled by random variables.
      - The expected value is $E(P_n)=Pe^{R_1}e^{(n-1)\mu+\frac{(n-1)\sigma^2}{2}}$ where $e^{R_2+\cdots+R_n} \sim LogNormal((n-1)\mu,(n-1)\sigma^2).$

## My Example

Suppose X ~ LogNormal(0.2,0.3²). Calculate:

  (a) Expectation E(X)

  (b) Variance Var(X)

  (a)

  $$
  E(X) = e^{\mu+\frac{\sigma^2}{2}} = e^{0.2+\frac{0.3^2}{2}} \approx 1.284
  $$

  (b)

  $$
  Var(X) = e^{2\mu+\sigma^2}(e^{\sigma^2}-1) = e^{2(0.2)+0.3^2}(e^{0.3^2}-1) \approx 0.169 
  $$
  
## Solved exercises

### Exercise 5.1

The interest rate applicable in one year's time for a one year deposit is modelled by the random variable $R:$

| Interest rate ($R$) | Probability |
|---|---|
| $3\%$ | $0.3$ |
| $3.5\%$ | $0.7$ |

You place a deposit of £P in a year's time for one year. Find how much money you will have at the end of the deposit term, and its expected value, under each of the following conventions.

**(a)** $R$ is the continuously compounded rate, so that cash grows by a factor of $\exp(R)$.

**(b)** $R$ is the effective (spot) rate, so that cash grows by a factor of $1+R$.

**(a)**

$$
E(P\exp(R)) = 0.3(Pe^{0.03})+0.7(Pe^{0.035}) = P(0.3e^{0.03}+0.7e^{0.035}) \approx 1.03407P
$$

**(b)**

$$
E(P(1+R)) = 0.3(1.03P)+0.7(1.035P) = 0.309P+0.7245P = 1.0335P
$$

### Exercise 5.2
Take the same random interest rate $R$ as in Exercise 1,

| Interest rate ($R$) | Probability |
|---|---|
| $3\%$ | $0.3$ |
| $3.5\%$ | $0.7$ |

and treat it as a continuously compounded annual rate, so that over one year a deposit grows by the factor $\exp(R)$.

**(a)** Find the expected rate $E(R)$.

**(b)** Find $\exp(E(R))$, the growth factor of your deposit using the expected rate.

**(c)** Find $E(\exp(R))$, the expected growth factor.

**(d)** Should $E(\exp(R))$ not be the same as $\exp(E(R))$?

### Solution 5.2

**(a)**

$$
E(R) = 0.3(0.03)+0.7(0.035) = 0.009+0.0245 = 0.0335=3.35\\%.
$$

**(b)**

$$
\exp(E(R)) = e^{0.0335} = 1.03407.
$$

**(c)**

$$
E(\exp(R)) = 0.3e^{0.03}+0.7e^{0.035} = 0.3(1.03045)+0.7(1.03562) = 1.03407.
$$

**(d)** No, they should not be the same.

## Spreadsheet

[05-Stochastic-Interest-Rates.xlsx](../spreadsheets/05-Stochastic-Interest-Rates.xlsx): This spreadsheet compares the expected value of an investment with the possible outcomes when interest rates are uncertain. The user can enter an initial investment and number of years in cells B3 and B4, alongside two possible continuously compounded interest rates and their probabilities in cells B4, B5, C4, and C5. The spreadsheet calculates the expected interest rate, final investment value under both outcomes, and the expected value of the investment. It also calculates the standard deviation of the possible outcomes. It finally compares the expected investment value with the value calculated using the expected interest rate. 
