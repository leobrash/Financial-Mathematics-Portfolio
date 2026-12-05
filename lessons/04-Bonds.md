# 4. Bonds

[Back to contents](../README.md)

## Summary

# Bonds

- Bonds are contracts issued by a government or company in order to raise capital. A bondholder purchases a bond from a bond issuer and is paid back over time.

- Components of a bond:
  - **Principal (P):** The cost of the bond.
  - **Face Value (F):** The amount being loaned.
  - **Coupons (C) and Redemption (R):** A bond consists of a fixed stream of payments known as coupons (C), and a final lump sum at expiry, determined by the face value times the redemption rate (R).
    - Coupons are determined by a coupon rate, c.
    - For an annual coupon:
      $$C=cF.$$
    - For a semi-annual coupon:
      $$C=\frac{c}{2}.F$$ 
  - Expiry and maturity both refer to the time when the bond ends.

## Zero Coupon Bonds

- A bond that has no coupons. It pays an amount F at a future time T and nothing beforehand.
- The fair value of a zero-coupon bond paying F at time T is:

  $$D(T)F$$

- The present value of a zero-coupon bond is:

  $$\frac{1}{(1+r)^T}$$

## Bonds with Coupons

- **Value of a bond:** The bond yield is the annualised return of the bond.

  $$\frac{1}{T}\left(\frac{F-P}{P}\right)$$

- **Fair Price:**

  $$\sum_{i=1}^{n}D(t_i)C_i+D(t_n)RF$$

- **Present Value:**

  $$PV=\frac{1}{1+r}C+\frac{1}{(1+r)^2}C+\cdots+\frac{1}{(1+r)^T}C+\frac{1}{(1+r)^T}RF$$

## My Example

Find the present value of a 2-year bond with a face value of £50,000, with annual coupon payments of 2%. Use the interest rate r = 1.3%.

$$PV=\frac{0.02\times 50000}{1+0.013}+\frac{0.02\times 50000}{(1+0.013)^2}+\frac{50000}{(1+0.013)^2}$$

$$PV=£50,686.58$$

## Solved exercises

### Exercise 4.1

### Exercise 4.3

## Spreadsheet

[03-Immunization.xlsx](../spreadsheets/04-Bonds.xlsx): 
