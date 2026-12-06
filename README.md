# Retail Discount Strategy Analysis (Capstone 1)

**Tools:** Excel (statistical tests), Tableau Public
**Story:** [View the Tableau story](https://public.tableau.com/app/profile/wes.burns/viz/RetailPricingAnalysisCapstone1/RetailPricingAnalysis)

<img width="1099" height="509" alt="Capstone SS" src="https://github.com/user-attachments/assets/0eacdfa3-1203-42c3-944a-72662b52d6b3" />

## Business question
Over 2022 and 2023, a five-store retailer gave away **$55.2 million in discounts**, about 10% of $549.5 million in gross sales. Is the discount strategy paying for itself?

**Goal:** test whether deeper discounts, promotions and pricing below competitors actually sell more units, and give leadership a clear yes or no with a recommendation for the discount budget.

## Data
- Retail store inventory dataset: 5 stores, 5 categories, 4 regions, about 10 million units sold
- Daily records of units sold, price, discount, promotion flag, competitor price and inventory level
- Limit: the data appears synthetic, so results show a pattern, not proof of cause

## Approach
1. Explored how sales behave (distribution, monthly trend, differences by store, category and region)
2. Tested four hypotheses, one per pricing lever:
   - Deeper discounts sell more units (ANOVA)
   - Promotion days sell more units (t-test)
   - Pricing below competitors sells more units (regression)
   - Some categories are more price sensitive than others (price elasticity)
3. Presented the results as a plain-language Tableau story for a non-technical audience

<img width="687" height="511" alt="Capstone Issue Tree" src="https://github.com/user-attachments/assets/b32cbe88-a1a8-4aa9-a220-15933cc33f91" />


## Key findings
- **Discounts did not lift sales.** Units stayed flat from 0% to 20% off while revenue per sale fell about 19%.
- **Promotions did not lift sales.** Regular days sold 5.01M units and promotion days 4.95M.
- **Competitor pricing made no difference.** Cheaper, matched and pricier sales all averaged about 136 units.
- **No category is price sensitive.** Every category's elasticity sits near zero.
- **Inventory is the real driver.** More stock on hand means more units sold (R squared 0.35). Below 100 units on hand, a typical sale was 38 units; with 200 or more, it was 174.

## Recommendations
1. **Cap discounts at 10%.** The 15% and 20% tiers gave away $38.9M with no extra units; capping would have kept an estimated $16.7M over two years.
2. **Keep at least 100 units on hand** in every store, starting with the five top sellers.
3. **Run a controlled price test** on one low-volume category in one store before any broader change.

## Statistical results (for reference)
| Test | Result |
|---|---|
| Discount level vs units (ANOVA) | F = 0.29, p = 0.89 |
| Promotion vs units (t-test) | t = -0.08, p = 0.94 |
| Competitor price gap vs units (regression) | R squared near 0, p = 0.65 |
| Price elasticity by category | -0.009 to +0.016 |
| Inventory vs units (regression) | R squared = 0.35 |

---
Part of the Springboard Data Analytics Career Track.
