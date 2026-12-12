# CAIIB BFM

## Module A : International Banking

Here are the formulas and calculation rules covered in the CAIIB BFM Module A numerical session.

### 1. TT Buying & TT Selling Rates (with Exchange Margin)

**TT Buying Rate** (used for inward remittances when the bank buys foreign currency):

$$\text{TT Buying Rate} = \text{Interbank Buying (Bid) Rate} - \text{Exchange Margin}$$

**TT Selling Rate** (used for outward remittances when the bank sells foreign currency):

$$\text{TT Selling Rate} = \text{Interbank Selling (Ask) Rate} + \text{Exchange Margin}$$

### 2. Cross Currency Rates

Used to find the exchange rate between two currencies via a third currency (typically USD) when a direct quote is unavailable.

**Cross Currency Selling Rate (Ask)** (e.g., EUR/INR):

$$\text{EUR/INR (Ask)} = \text{USD/INR (Ask)} \times \text{EUR/USD (Ask)}$$

**Cross Currency Buying Rate (Bid)** (e.g., GBP/INR):

$$\text{GBP/INR (Bid)} = \text{GBP/USD (Bid)} \times \text{USD/INR (Bid)}$$

### 3. Forward Exchange Rates (Premium & Discount)

**General Formula:**

$$\text{Forward Rate} = \text{Spot Rate} + \text{Forward Premium} \quad (\text{or } - \text{Forward Discount})$$

**With Forward Premium:**

Forward Buying Rate (with exchange margin):

$$\text{Forward Buying Rate} = \text{Spot Buying Rate} + \text{Forward Premium} - \text{Exchange Margin}$$

Forward Selling Rate:

$$\text{Forward Selling Rate} = \text{Spot Selling Rate} + \text{Higher Forward Premium}$$

**With Forward Discount:**

Forward Buying Rate:

$$\text{Forward Buying Rate} = \text{Spot Buying Rate} - \text{Higher Forward Discount}$$

Forward Selling Rate:

$$\text{Forward Selling Rate} = \text{Spot Selling Rate} - \text{Lower Forward Discount}$$

### 4. Annualized Forward Premium (%)

$$\text{Annualized Forward Premium (\%)} = \left(\frac{\text{Forward Rate} - \text{Spot Rate}}{\text{Spot Rate}}\right) \times \left(\frac{12}{n}\right) \times 100$$

*(where $n$ is the number of months in the forward period)*

### 5. Exporter Gain from Forward Cover

- Forward Proceeds $= \text{Foreign Currency Amount} \times \text{Forward Rate}$
- Spot Proceeds $= \text{Foreign Currency Amount} \times \text{Spot Buying Rate}$
- Additional INR Received (Gain) $= \text{Forward Proceeds} - \text{Spot Proceeds}$

### 6. Export Bill Discounting / Purchase (Net Proceeds)

- INR Bill Value (Nominal Value) $= \text{Foreign Currency Bill Amount} \times \text{Buying Rate}$
- Discount / Interest Charges $= \text{INR Bill Value} \times \text{Interest Rate (\%)} \times \left(\frac{\text{Days}}{365}\right)$

**Bank Commission** (always calculated on the nominal INR Bill Value):

$$\text{Commission} = \text{INR Bill Value} \times \text{Commission Rate (\%)}$$

**Net Proceeds to Exporter:**

$$\text{Net Amount} = \text{INR Bill Value} - \text{Discount (Interest)} - \text{Commission}$$

### 7. Forward Contract Cancellation Loss

- Loss per Unit of Foreign Currency $= \text{Cancellation Market Selling Rate} - \text{Contracted Forward Rate}$
- Total Cancellation Loss $= \text{Contract Amount} \times \text{Loss per Unit}$

### 8. Interest Arbitrage Profit

- Interest Rate Differential $= \text{Investment Interest Rate} - \text{Borrowing Interest Rate}$

**Arbitrage Profit:**

$$\text{Arbitrage Profit} = \text{Principal Amount} \times \text{Interest Rate Differential (\%)} \times \left(\frac{\text{Days}}{365}\right)$$

*(Use $\frac{\text{Months}}{12}$ if the period is given in months)*

### 9. Forex Settlement Date Rules

| Settlement Type | Rule |
| --- | --- |
| Cash / Ready | $T$ (same day as the deal date) |
| Tom (Tomorrow) | $T + 1$ working day |
| Spot | $T + 2$ working days |
| Forward | Any future date beyond the Spot date |

*(Exclude weekends and banking holidays in any of the involved countries when counting working days)*

### 10. Import LC Exchange Rate Impact (Additional INR Liability)

- Increase in Rate $= \text{Selling Rate on Payment Date} - \text{Rate on LC Issue Date}$
- Additional INR Liability $= \text{LC Amount} \times \text{Increase in Rate}$

### 11. Forfaiting Discount Calculation

**Discount:**

$$\text{Discount} = \text{Bill Amount} \times \text{Discount Rate (\%)} \times \left(\frac{\text{Days}}{360}\right)$$

*(Uses a 360-day year when specified, or 365 days otherwise)*

- Net Proceeds $= \text{Bill Amount} - \text{Discount}$

### 12. TCS under Liberalised Remittance Scheme (LRS)

**Annual Remittance Limit:** USD 250,000 per financial year without prior RBI approval.

**TCS Threshold & Rates (effective April 1, 2026):**

| Remittance Threshold & Purpose | Applicable TCS Rate |
| --- | --- |
| Up to ₹10 lakh cumulative remittance in a financial year | Nil |
| Above ₹10 lakh for Education (self-funded) or Medical Treatment | 2% on the excess amount |
| Above ₹10 lakh for Other Remittances (e.g., foreign securities investment) | 20% on the excess amount |

- Total TCS $= \sum \left(\text{Remittance Amount Exceeding ₹10 lakh} \times \text{Applicable TCS Rate}\right)$

---

## Module B : Risk Management

### 1. Portfolio & Volatility

**Portfolio Expected Return:**

- $\text{Expected Return } (R_p) = (W_A \times R_A) + (W_B \times R_B)$

*(where $W$ is the weightage of each investment in the total portfolio and $R$ is the expected return)*

**Square Root of Time Rule (Volatility):**

- $\text{Volatility over } t \text{ days} = \text{Daily Volatility} \times \sqrt{t}$

**Rearranged for Daily Volatility:**

- $\text{Daily Volatility} = \frac{\text{Volatility over } t \text{ days}}{\sqrt{t}}$

### 2. Bond Valuation, Duration & Sensitivity

**Present Value (PV) of Future Cash Flows:**

- $\text{PV} = \frac{\text{Future Cash Flow}}{(1 + r)^t}$

*(where $r$ is the interest rate/YTM and $t$ is the time period)*

**Macaulay Duration:**

- $\text{Macaulay Duration} = \frac{\sum (t \times \text{PV of Cash Flow}_t)}{\text{Bond Price}}$

**Modified Duration:**

- $\text{Modified Duration} = \frac{\text{Macaulay Duration}}{1 + \frac{y}{m}}$

*(where $y$ is the Yield to Maturity (YTM) and $m$ is the number of interest payments per year, e.g., $2$ for semi-annual)*

**Bond Price Sensitivity (using Modified Duration):**

- $\text{Percentage Change in Price} = -\text{Modified Duration} \times \text{Change in Yield}$
- $\text{Portfolio Loss} = \text{Portfolio Value} \times \text{Percentage Price Decline}$

**Price Impact using Basis Point Value (BPV):**

- $\text{Price Impact (Loss)} = \text{BPV} \times \text{Face Value (in crores)} \times \text{Change in Basis Points}$

**Price Volatility of a Bond:**

- $\text{Change in Bond Value} = \text{BPV} \times \text{Yield Volatility (in basis points)}$
- $\text{Price Volatility (\%)} = \frac{\text{Change in Bond Value}}{\text{Face Value}} \times 100$

### 3. Market Risk & Value at Risk (VaR)

**1-Day Value at Risk (VaR):**

- $\text{1-Day VaR} = \text{Portfolio Value} \times \text{Daily Volatility (Standard Deviation)} \times Z\text{-value}$

*(where the $Z$-value corresponds to the confidence level, such as $2.33$ for $99\%$ confidence)*

**Vertical Disallowance (General Market Risk):**

- $\text{Disallowed Amount} = \text{Matched Position (within the same maturity band)} \times 5\%$

### 4. Capital Adequacy & Risk-Weighted Assets (Basel III)

**Risk-Weighted Assets (RWA) from Exposures:**

- $\text{Total RWA} = \sum (\text{Exposure} \times \text{Risk Weight})$

**Total RWA Across Risk Categories:**

- $\text{Total RWA} = \text{RWA}_{\text{Credit Risk}} + \text{RWA}_{\text{Market Risk}} + \text{RWA}_{\text{Operational Risk}}$

**RWA from Capital (at 8% International Norm):**

- $\text{RWA} = \text{Capital} \times \frac{100}{8} = \text{Capital} \times 12.5$

**Capital Adequacy Ratio (CRAR / CAR):**

- $\text{CRAR} = \frac{\text{Total Capital}}{\text{Risk-Weighted Assets}} \times 100$
- $\text{Total Capital} = \text{Tier 1 Capital} + \text{Tier 2 Capital}$
- $\text{Tier 1 Capital} = \text{Common Equity Tier 1 (CET1)} + \text{Additional Tier 1 (AT1)}$

**Basel III Leverage Ratio:**

- $\text{Leverage Ratio} = \frac{\text{Tier 1 Capital}}{\text{Total Exposure}} \times 100$

### 5. Credit & Operational Risk

**Credit Risk Mitigation (Adjusted Exposure After Haircuts):**

- $\text{Exposure After Haircut} = \text{Current Exposure} + \text{Exposure Haircut}$
- $\text{Collateral After Haircut} = \text{Collateral Value} - \text{Collateral Haircut}$
- $\text{Adjusted Credit Exposure } (E^*) = \text{Exposure After Haircut} - \text{Collateral After Haircut}$

*(adjusted further for currency mismatch if applicable)*

**Operational Risk Capital (Basic Indicator Approach):**

- $\text{Average Gross Income} = \text{Average of positive annual gross incomes over the past 3 years}$

*(excluding years with negative or zero income from both numerator and denominator)*

- $\text{Operational Risk Capital} = \text{Average Gross Income} \times \alpha$

*(where $\alpha = 15\%$)*

### 6. Liquidity Ratios

**Liquidity Coverage Ratio (LCR):**

- $\text{LCR} = \frac{\text{Stock of High-Quality Liquid Assets (HQLA)}}{\text{Total Net Cash Outflows over the next 30 calendar days}} \times 100$

*Note: HQLA is calculated after subtracting any applicable asset haircuts.*

**Net Stable Funding Ratio (NSFR):**

- $\text{NSFR} = \frac{\text{Available Stable Funding (ASF)}}{\text{Required Stable Funding (RSF)}} \times 100$

*Note: ASF is the sum of each funding source multiplied by its stability percentage.*

---

## Module C : Treasury Management

### 1. Money Market & Treasury Arbitrage

**Treasury Arbitrage Profit:**

$$\text{Profit} = \text{Principal} \times (R_i - R_b) \times \frac{t}{100 \times 360}$$

*(where $R_i$ is the interest rate earned on investment, $R_b$ is the interest rate paid on borrowing/deposits, $t$ is the tenure in days, and $360$ is the day-count basis used in the problem)*

**Implicit Yield of a Treasury Bill (T-Bill):**

$$\text{Implicit Yield (\%)} = \frac{\text{Face Value} - P}{P} \times \frac{365}{d} \times 100$$

*(where $P$ is the purchase/issue price and $d$ is the days to maturity, assuming a 365-day year)*

### 2. Bonds, Yield & Duration

**Current Yield of a Bond:**

$$\text{Current Yield (\%)} = \frac{\text{Annual Coupon}}{\text{Market Price}} \times 100$$

**Bond Price (Present Value Method):**

$$\text{Bond Price} = \sum \frac{\text{Future Cash Flow}_t}{(1 + \text{Yield})^t}$$

*(For example, on a 2-year bond, the Year 1 cash flow is the annual coupon, and the Year 2 cash flow is the annual coupon plus the principal repayment)*

**Approximate Yield to Maturity (YTM):**

$$\text{Approximate YTM (\%)} = \frac{C + \frac{\text{Face Value} - P}{n}}{\frac{\text{Face Value} + P}{2}} \times 100$$

*(where $C$ is the annual coupon amount, $P$ is the current market price, and $n$ is the remaining years to maturity)*

**Weighted Average Macaulay Duration of a Bond Portfolio:**

$$\text{Portfolio Macaulay Duration} = \frac{\sum (\text{Market Value}_i \times \text{Macaulay Duration}_i)}{\sum \text{Market Value}_i}$$

**Modified Duration:**

$$\text{Modified Duration} = \frac{\text{Macaulay Duration}}{1 + \frac{\text{Yield}}{m}}$$

*(where $\text{Yield}$ is expressed in decimals and $m$ is the number of coupon payments per year—e.g., $2$ for semi-annual)*

**Bond Price Sensitivity (% Change in Bond Price):**

$$\text{\% Change in Bond Price} = -\text{Modified Duration} \times \Delta \text{Yield} \times 100$$

*(The negative sign reflects the inverse relationship between yield and bond price; $\Delta \text{Yield}$ is in decimals)*

**Expected Bond Portfolio Loss:**

$$\text{Expected Loss} = \text{Portfolio Value} \times |\text{\% Change in Bond Price}|$$

### 3. Reserve Ratios & Market Risk

**Cash Reserve Ratio (CRR) & Statutory Liquidity Ratio (SLR):**

$$\text{Required CRR} = \text{NDTL} \times \text{Required CRR \%}$$

$$\text{Required SLR} = \text{NDTL} \times \text{Required SLR \%}$$

*(Note: Both are calculated using the NDTL of the second preceding reporting fortnight, where each fortnight is 14 days)*

**Value at Risk (1-Day VaR):**

$$\text{VaR} = V \times \sigma \times Z$$

*(where $V$ is the portfolio value, $\sigma$ is the daily return volatility in decimals, and $Z$ is the Z-score for the confidence level, such as $2.33$ for $99\%$)*

### 4. Forex, Swaps & Options

**Annualized Forward Premium & Arbitrage Gain:**

$$\text{Annualized Forward Premium (\%)} = \frac{\text{Forward Rate} - \text{Spot Rate}}{\text{Spot Rate}} \times \frac{365}{\text{Days}} \times 100$$

$$\text{Total Foreign Return (\%)} = \text{Annualized Forward Premium (\%)} + \text{Foreign Interest Rate (\%)}$$

$$\text{Arbitrage Gain (\%)} = \text{Total Foreign Return (\%)} - \text{Domestic Interest Rate (\%)}$$

**Interest Rate Swap (Net Settlement):**

$$\text{Interest Leg} = \text{Notional Principal} \times \text{Interest Rate} \times \frac{\text{Days in Period}}{\text{Day Count Basis}}$$

$$\text{Net Settlement} = \text{Interest Received} - \text{Interest Paid}$$

**Options Net Profit (Buyer):**

**Call Option:**

- Effective Cost = $\text{Strike Price} + \text{Premium}$

$$\text{Net Profit} = \big(\text{Spot Rate at Expiry} - (\text{Strike Price} + \text{Premium})\big) \times \text{Contract Size}$$

**Put Option:**

- Effective Selling Price = $\text{Strike Price} - \text{Premium}$

$$\text{Net Profit} = \big((\text{Strike Price} - \text{Premium}) - \text{Market Price at Expiry}\big) \times \text{Number of Shares}$$

### 5. Banking Profitability & Equity Dilution

**Net Interest Income (NII) & Net Interest Margin (NIM):**

$$\text{NII} = \text{Interest Income} - \text{Interest Expenses}$$

*(When repricing occurs mid-year, interest expense is calculated separately for the periods before and after the rate change)*

$$\text{NIM (\%)} = \frac{\text{Net Interest Income}}{\text{Net Earning Assets}} \times 100$$

**Equity Dilution (Convertible Bonds):**

$$\text{New Equity Shares Issued} = \frac{\text{Outstanding Convertible Bond Amount}}{\text{Conversion Price per Share}}$$

$$\text{Promoter Shareholding After Conversion (\%)} = \frac{\text{Promoter Shares}}{\text{Existing Shares} + \text{New Shares}} \times 100$$

---

## Module D : Balance Sheet Management

### 1. Profitability & Interest Margins

- Net Interest Income (NII) = $\text{Interest Income} - \text{Interest Expenses}$
- Average Total Assets = $\frac{\text{Opening Total Assets} + \text{Closing Total Assets}}{2}$
- Net Interest Margin (NIM) = $\frac{\text{Net Interest Income}}{\text{Average Total Assets}} \times 100$
- Total Income = $\text{Interest Income} + \text{Fee Income} + \text{Treasury Income}$
- Total Expenses = $\text{Interest Expenses} + \text{Staff Cost} + \text{Operating Cost}$
- Profit Before Provision and Tax = $\text{Total Income} - \text{Total Expenses}$
- Profit After Tax and All Items = $\text{Profit Before Provision and Tax} - \text{Provisions} - \text{Tax}$
- Annual Interest Expense (with Mid-Year Deposit Repricing) = $\left(\text{Deposit} \times \text{Rate}_1 \times \frac{\text{Months}_1}{12}\right) + \left(\text{Deposit} \times \text{Rate}_2 \times \frac{\text{Months}_2}{12}\right)$

### 2. Capital Adequacy & Leverage (Basel Norms)

- Economic Equity Ratio = $\frac{\text{Shareholder Funds}}{\text{Total Assets}} \times 100$
- Tier 1 Capital = $\text{Common Equity Tier 1 (CET1)} + \text{Additional Tier 1 (AT1)}$
- Total Capital = $\text{Tier 1 Capital} + \text{Tier 2 Capital}$
- CET1 Ratio = $\frac{\text{CET1 Capital}}{\text{Total Risk-Weighted Assets (RWA)}} \times 100$
- Tier 1 Ratio = $\frac{\text{Tier 1 Capital}}{\text{Total RWA}} \times 100$
- Capital to Risk-Weighted Assets Ratio (CRAR) = $\frac{\text{Total Capital}}{\text{Total RWA}} \times 100$
- Total RWA = $\text{RWA}_{\text{Credit Risk}} + \text{RWA}_{\text{Market Risk}} + \text{RWA}_{\text{Operational Risk}}$
- RWA from Capital Charge (Market / Operational Risk) = $\text{Capital Charge} \times 12.5$ *(derived using $\frac{100}{8}$ based on the 8% international standard)*
- Maximum Allowed Total RWA (under Capital Constraint) = $\text{Eligible Capital} \times \frac{100}{\text{Required CRAR (\%)}}$
- Additional RWA Capacity = $\text{Maximum Allowed Total RWA} - \text{Existing RWA}$
- Maximum New Lending = $\text{Additional RWA Capacity} \times \frac{100}{\text{Risk Weight (\%)}}$
- Leverage Ratio = $\frac{\text{Capital}}{\text{Total Exposure}} \times 100$

### 3. Non-Performing Assets (NPA) & Provisioning

- Excess Drawing (Out-of-Order Cash Credit) = $\text{Withdrawn / Outstanding Balance} - \text{Drawing Power (Limit)}$
- Provision on Substandard Exposure (Secured Portion) = $15\% \times \text{Secured Amount}$
- Provision on Substandard Exposure (Unsecured Portion) = $25\% \times \text{Unsecured Amount}$
- Total Substandard Provision = $\text{Secured Provision} + \text{Unsecured Provision}$
- Provisioning Coverage Ratio (PCR) = $\frac{\text{Eligible Provisions}}{\text{Gross NPAs}} \times 100$

### 4. Asset-Liability Management (ALM), Duration & Rate Sensitivity

- Permitted Shortfall (Mismatch Limit) = $\text{Cumulative Cash Outflows} \times \text{Internal Mismatch Limit (\%)}$
- Excess Shortfall Over Limit = $\text{Actual Shortfall (Negative Mismatch)} - \text{Permitted Shortfall}$
- NII Impact from Repricing Gap (per period) = $\text{Gap} \times \text{Change in Interest Rate} \times \frac{\text{Months}}{12}$
- Total Change in Annual NII (Multiple Buckets) = $\text{Impact}_{\text{First Half}} + \text{Impact}_{\text{Second Half}}$
- Change in Economic Value of Equity ($\Delta\text{EVE}$) = $-(\text{Duration Gap}) \times \text{Asset Value} \times \Delta\text{Yield}$ *(with $\Delta\text{Yield}$ in basis points converted to decimal)*
- Market Value Weight ($W_i$) = $\frac{\text{Market Value of Bond}_i}{\text{Total Market Value of Portfolio}}$
- Portfolio Modified Duration = $(W_1 \times D_1) + (W_2 \times D_2)$

### 5. Risk-Adjusted Performance (RAROC & EVA)

- Risk-Adjusted Profit = $\text{Interest Income} + \text{Fees} - \text{Interest Expenses} - \text{Operating Cost} - \text{Credit Loss}$
- Risk-Adjusted Return on Capital (RAROC) = $\frac{\text{Risk-Adjusted Profit}}{\text{Economic Capital}} \times 100$
- Capital Charge = $\text{Economic Capital} \times \text{Required Return on Economic Capital (\%)}$
- Economic Value Added (EVA) = $\text{Risk-Adjusted Profit} - \text{Capital Charge}$

### 6. Liquidity Management

- Total Available Liquidity Sources = $\text{Opening Liquidity} + \text{Expected Inflows} + \text{Committed Emergency Facility}$
- Total Liquidity Usages = $\text{Contractual Outflows} + \text{Contingent Credit Line Drawings}$
- Closing Usable Liquidity = $\text{Total Available Sources} - \text{Total Usages}$
- Liquid Assets to Short-Term Liabilities Ratio = $\frac{\text{Liquid Assets}}{\text{Short-Term Liabilities}} \times 100$
- Realized Funds (After Liquidation Haircut) = $\text{Market Value of Security} \times \text{Realizable Percentage}$
- Residual Funding Gap (Shortfall) = $\text{Required Funds} - \text{Realized Funds}$
