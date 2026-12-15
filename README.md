
   # Financial Analysis & Capital Budgeting Models in Excel

### Executive Summary
This project demonstrates end-to-end financial modeling and investment evaluation in **Microsoft Excel**. Using core time-value-of-money and capital budgeting functions, the workbook evaluates loan repayment structures, interest front-loading, irregular cash flow valuations, and discount-rate sensitivity to support data-driven borrowing and capital allocation decisions.

---

## 1. Equated Monthly Installment (EMI) Model
![EMI Formula](EMI%20Formula%5D(slide-1.png).png)

## 2. Loan Amortization & Cumulative Payment Schedule
![Amortization Schedule](Amortization%20Schedule%5D(slide-2.png).png)

## 3. Term Loan Valuation & Investment NPV Comparison
![Term Loan and Investment NPV](Term%20Loan%20&%20Investment%20NPV%5D(slide-3.png).png)

## 4. Irregular Cash Flow Valuation (XNPV) & Sensitivity Analysis
![XNPV and Sensitivity Analysis](XNPV%20&%20Sensitivity%20Analysis%5D(slide-4.png).png)

## 5. Internal Rate of Return (IRR) & Multiple-IRR Scenarios
![IRR Models](IRR%20&%20MIRR%20Models%5D(slide-5.png).png)

## 6. Modified Internal Rate of Return (MIRR) & Discount Rate Testing
![Discount Rate and MIRR](Discount%20Rate%20&%20MIRR%5D(slide-6.png).png)

## 7. Project Summary Report
![Summary Report](Summary%20Report%5D(slide-7.png).png)

---
## Key Business Insights

* **Amortization & Interest Front-Loading:** In the ₹1,00,000 short-term loan model (8 months at 16% APR, EMI of ₹13,261.59), interest payments are heavily front-loaded—starting at ₹1,300.00 in Month 1 and dropping to ₹169.94 by Month 8—while principal repayment accelerates over time. Cumulative interest between Months 2 and 3 alone totals ₹2,132.23 (`CUMIPMT`) versus ₹24,352.30 in principal paid (`CUMPRINC`).
* **Capital Allocation & Investment Selection:** Comparing two 3-year capital projects at a 20% discount rate shows that **Investment 2** outperforms **Investment 1** across all payment timing assumptions—generating a higher end-of-year NPV (**₹5,092.59** vs. **₹4,976.85**) and beginning-of-year NPV (**₹10,162.04** vs. **₹5,972.22**) despite a lower nominal net cash flow (₹7,000 vs. ₹8,000), highlighting the impact of earlier cash inflows.
* **Irregular Cash Flow Valuation (`XNPV`):** Incorporating exact transaction dates reduces the net present value from **₹17,523.65** to **₹13,940.18** when accounting for an initial zero-cash-flow holding period starting March 2015, demonstrating how delayed capital deployment erodes time-value returns.
* **Rate Sensitivity & Multiple IRR Traps:** Sensitivity modeling across discount rates from 8.00% to 12.00% reveals a breakeven hurdle rate (IRR) of **10.53%**, where NPV crosses zero (-₹0.12). Furthermore, non-conventional cash flows (`-20,000`, `82,000`, `-60,000`, `2,000`) produce dual IRRs (**-9.59%** and **216.09%**), whereas **MIRR (7%)** resolves this ambiguity by separating the financing cost (10%) from the reinvestment rate (12%).

---

## Strategic Recommendations

* **Prioritize Early-Stage Principal Prepayments:** Borrowers should target extra principal payments during the first half of a loan's tenure (such as Months 1–3) when interest charges represent the largest share of each EMI, maximizing total interest savings.
* **Use `XNPV` Over Standard `NPV` for Real-World Projects:** Financial teams should evaluate irregular project schedules using date-specific `XNPV` models rather than standard period-based `NPV` to avoid overestimating returns when cash inflows are delayed.
* **Adopt `MIRR` for Non-Conventional Cash Flows:** When evaluating projects with alternating positive and negative cash flows (such as mid-project capital expenditures or decommissioning costs), decision-makers should rely on **MIRR** rather than standard **IRR** to prevent misleading multiple-rate signals and unrealistic reinvestment assumptions.
* **Optimize Payment Timing & Loan Tenures:** For long-term high-value loans (such as the ₹50,00,000 model over 25 years), structuring payments at the beginning of each period (`Type = 1`) or negotiating shorter repayment terms (`NPER`) significantly lowers lifetime borrowing costs.

---

## Tools & Excel Functions Used

* **Microsoft Excel:** Financial modeling, loan amortization schedules, and sensitivity tables.
* **Loan & Debt Functions:** `PMT` (EMI calculation), `IPMT` & `PPMT` (monthly interest/principal split), `CUMIPMT` & `CUMPRINC` (cumulative payments), `RATE` (effective interest rate), and `NPER` (loan duration).
* **Capital Budgeting & Valuation Functions:** `PV` (Present Value), `NPV` (Net Present Value), `XNPV` (date-based NPV), `IRR` (Internal Rate of Return), and `MIRR` (Modified Internal Rate of Return).
* **GitHub:** Version control and portfolio documentation.
