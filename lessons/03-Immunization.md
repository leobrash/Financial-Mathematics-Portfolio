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
PV = 1500e^{-0.04(3)} + 1500e^{-0.04(4)} \approx £2608.
$$

$$
\tau = \frac{3(1500e^{-0.04(3)})+4(1500e^{-0.04(4)})}{2608} \approx 3.49 \text{ years.}
$$

$$
\tau_{\text{eff}} = \tau
$$

Since the rate is continuously compounded.

$$
c = \frac{3^2(1500e^{-0.04(3)})+4^2(1500e^{-0.04(4)})}{2608} \approx 12.43.
$$

### Exercise 3.5

Suppose that a company has assets that pay £2 million in 1 year’s time and £14 million in 2 years’ time and liabilities of £9 million due in 3 years’ and 4 years’ time. Assume the nominal interest rate is 7.54%.

**(a)** Verify that the present value of the assets and liabilities of the company are equal (to 3 significant figures).

**(b)** Approximately estimate the duration of the assets and liabilities. Is this sequence of cash-flows first-order immunised? What would happen to this company if rates unpredictably varied a bit.

**(c)** Determine the profit or loss, expressed as a present value, that the fund would make on its total assets and liabilities if the interest rate increased to 8%.

**(a)**

$$
V_A = 2\left(\frac{1}{1+0.0754}\right) + 14\left(\frac{1}{1+0.0754}\right)^2 \approx £13.9 \text{ million}.
$$

$$
V_L = 9\left(\frac{1}{1+0.0754}\right)^3 + 9\left(\frac{1}{1+0.0754}\right)^4 \approx £13.9 \text{ million}.
$$

**(b)**

The assets have duration $\leq 2$ years and the liabilities have duration $\geq 3$ years.

Therefore, this sequence of cash flows is not first-order immunized.

If interest rates increase net profits increase and vice versa.

**(c)**

$$
V_A = 2\left(\frac{1}{1+0.08}\right) + 14\left(\frac{1}{1+0.08}\right)^2 \approx £13.9 \text{ million}.
$$

$$
V_L = 9\left(\frac{1}{1+0.08}\right)^3 + 9\left(\frac{1}{1+0.08}\right)^4 \approx £13.8 \text{ million}.
$$

$$
V_A - V_L = 0.094836 \text{ million} = £94,836.
$$

## Spreadsheet

[03-Immunization.xlsx](../spreadsheets/03-Immunization.xlsx): This spreadsheet is an automated Reddington immunization checker. It compares the present values of assets and liabilities and evaluates whether or not the three conditions are satisfied. The user may choose the desired interest rate in B3 and select either annual or continuous compounding from the dropdown in B4. The user may then enter up to 100 cash flow values and corresponding times in columns A and B. The spreadsheet then calculates the NPV, first derivative, second derivative, and then checks each if each of the three conditions hold. The result indicates whether the cash flow sequence satisfies all three conditions. 
