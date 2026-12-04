# 3. Immunization

[Back to contents](../README.md)

## Summary

- Immunization:
    - The structuring of cash-flows in ways to minimise risk. Known as hedging in investment banking.
    - NPV depends on the prevailing interest rate $r,$ so NPV for a sequence of cashflows is a function of $r$: $NPV(r)$.
    - Zero-order Immunization: A sequence of cash flows is said to be immune to zero order if $NPV(r_0)=0$ where $r_0$ is the prevailing interest rate.
    - First-order Immunization:
        - A sequence of cash flows is said to be immune to first order if $NPV(r_0)=0$ and $NPV'(r_0)=0$ where $r_0$ is the prevailing interest rate.
        - First-order immunization is independent of what rate we use. So a sequence of cashflows is first-order immune for a continuously compounded interest rate iff they are first-order immune for the annual compounded rate or any other rate.
    - Reddington Immunization:
        - A sequence of cash flows is said to be Reddington immunized if $NPV(r_0)=0$, $NPV'(r_0)=0$, and $NPV''(r_0)\geq 0$ where $r_0$ is the prevailing interest rate.
        - Reddington immunization is independent of what rates we use. So a sequence of cashflows are Reddington immune for a continuously compounded interest rate iff it is Reddington immune for the annual compounded rate or any other rates.

    - Separating Assets and Liabilities:
        - Positive cash flows are called assets and negative cash flows are called liabilities.
        - Zero-order immune if $NPV_+(r_0)=NPV_-(r_0)$ where $r_0$ is the prevailing interest rate.
        - First-order immune if $NPV_+(r_0)=NPV_-(r_0)$ and $NPV_+'(r_0)=NPV_-'(r_0)$ where $r_0$ is the prevailing interest rate.
        - Reddington immune if $NPV_+(r_0)=NPV_-(r_0)$, $NPV_+'(r_0)=NPV_-'(r_0)$, and $NPV_+''(r_0)\geq NPV_-''(r_0)$ where $r_0$ is the prevailing interest rate.

    - Duration ($\tau$): The duration of a sequence of positive cashflows is the weighted average of the payment times, weighted by the NPV of each cash flow.

      $$\tau = -\frac{NPV'(r_0)}{NPV(r_0)}$$ where $r_0$ is the prevailing interest rate.

        - Note: If  $NPV_+(r_0)=NPV_-(r_0)$ where $r_0$ is the prevailing interest rate and $\tau_+ = \tau_-,$ the sequence of cash flows is first-order immunized. 

    - Effective Duration ($\tau_{\text{eff}}$):
        - If $r$ is annually compounded then we use:

          $$\tau_{\text{eff}} = \frac{\tau}{1+r}.$$

        - If $r$ is continuously compounded:

          $$\\tau_{\text{eff}} = \tau. $$

    - Convexity ($c$): The weighted average of cash flow times squared weighted by the amount of each cash flow.

      $$c = \frac{NPV''(r_0)}{NPV(r_0)}$$ where $r_0$ is the continuously compounded rate.

## My Example

An investor receives £1,000 today and agrees to pay £1,050 in one year. The continuously compounded rate is 5%. Is this position immune to zero-order?

$$
NPV(r) = 1000 - 1050e^{-0.05(1)}
$$

$$
= 1000 - 998.79 = 1.21
$$

$NPV(r) \neq 0$, therefore not zero-order immunized.

## Solved exercises

### Exercise 3.2

Suppose the nominal interest rate is 4% and is continuously compounded. Compute the

- present value,
- duration,
- effective duration, and
- convexity

of the following cash-flow streams:

**(a)** An investment that pays you £1,000 at the end of year 2 and £500 at the end of year 3.

**(b)** A liability that requires you to pay £1,500 at the end of years 3 and 4.

**(a)**

$$PV = 1000e^{-0.04(2)} + 500e^{-0.04(3)} \approx £1367.$$

$$\tau = \frac{2(1000e^{-0.04(2)})+3(500e^{-0.04(3)})}{1367} \approx 2.32 \text{ years.}$$

$$
\tau_{\text{eff}} = \tau
$$

Since the rate is continuously compounded.

$$c = \frac{2^2(1000e^{-0.04(2)})+3^2(500e^{-0.04(3)})}{1367} \approx 5.62.$$

**(b)**

$$
PV = 1500e^{-0.04(3)} + 1500e^{-0.04(4)}
$$

$$
\approx £2608
$$

$$
\tau = \frac{3(1500e^{-0.04(3)})+4(1500e^{-0.04(4)})}{2608}
$$

$$
\approx 3.49 \text{ years}
$$

$$
\tau_{\text{eff}} = \tau
$$

Since the rate is continuously compounded.

$$
c = \frac{3^2(1500e^{-0.04(3)})+4^2(1500e^{-0.04(4)})}{2608}
$$

$$
\approx 12.43
$$

### Exercise 3.5

## Spreadsheet

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx): 

