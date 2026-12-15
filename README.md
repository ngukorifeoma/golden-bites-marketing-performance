# Golden Bites | Marketing Performance Dashboard

> **Note:** This is a simulated case study. The brand and all data are fictional and created for understanding Business Analysis.

**Author:** Ngukor Ifeoma Rita

## Business problem
Golden Bites is a biscuit brand that has been in the market for six years. Marketing spend rose over the last 12 months, but sales did not follow. This project asks: **where is marketing money failing to produce profitable growth, and where should it go next?**

## Dashboard preview
![Overview](images/page1-overview.png)
![Diagnosis and Opportunity](images/page2-diagnosis-opportunity.png)

## Data
1,800 campaigns from Nov 2024 to Oct 2026, covering 10 channels, 4 audience segments, 7 regions, 5 product variants and 5 promo offers. Currency: Nigerian Naira (₦). The dataset includes a case brief and a data dictionary.

## KPIs
| KPI | Meaning |
|---|---|
| Total Ad Spend / Total Revenue | Money in, sales out |
| **Contribution** | Revenue − COGS − Ad Spend (real profit from marketing) |
| ROAS | Revenue ÷ Ad Spend |
| Break-even ROAS | 1 ÷ Gross Margin %, the minimum ROAS needed to cover costs |
| New Customer Share | Share of conversions from first-time buyers |

## Key findings
- Overall, marketing barely broke even: ROAS 2.87x against a break-even of 2.87x (contribution ₦0.6M on ₦476M spent). ROAS has been below break-even since early 2026.
- That near-zero total hides big winners and losers. Seven channels earn about ₦78M, while **Outdoor / Billboard (−₦51M), Radio (−₦24M) and YouTube (−₦4M)** lose about ₦79M.
- Outdoor and Radio take 38% of spend. They stay below break-even for every audience.
- **Facebook Ads** fell from about 5.2x ROAS to about 1.6x.
- **Deep discounts lose money:** Buy 3 Get 1 Free (−₦11M) and 20% Discount (−₦6M).
- **Mature Adults (45+)** take 26% of spend and lose ₦55M. **Students (18-24)** take 15% of spend and return 4.28x, with 61% first-time buyers.

## Recommendations
1. Cut Outdoor / Billboard and Radio sharply, starting with a 50% reduction.
2. Refresh Facebook creative and cap frequency, or reduce its budget.
3. Move budget to Instagram, Google Search, TikTok, Campus Activation and WhatsApp.
4. Grow the Students and Young Professionals audiences through those channels.
5. Replace deep discounts with Free Sample or 10% offers.

**Expected impact:** stopping the Outdoor and Radio losses alone would lift contribution from ₦0.6M to about ₦75M, if nothing else changes. Moving ₦50M to the top five channels, assuming it earns half its historical return, adds about ₦34M.

**Limitations:** awareness effects over time are not measured in this data, so cuts should be phased and tested.

## Tools
Power BI (DAX measures, matrices, conditional formatting), Excel.

## How to view
- Quick look: open the PDF in the `dashboard` folder.
- Full interactive version: download the `.pbix` file and open it in Power BI Desktop.

## Files
- `data/`: simulated campaign dataset
- `dashboard/`: Power BI file and PDF export
- `images/`: dashboard screenshots
