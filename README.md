# Woolworths Dark Store Shelf Planner

![Cover](assets/cover-illustration.png)

Which grocery categories do customers buy together, and how should a dark
store lay out its aisles because of it?

**Report (PDF):** [report/Category-Correlation-Matrix.pdf](report/Category-Correlation-Matrix.pdf)

## Business problem
Dark-store layouts are often planned on category logic or gut feel. That can
mean longer pick paths and missed basket-building opportunities.

## Data
8,902 order lines, 100 customers, 10 categories, 25 products
(order_id, cust_id, customer_name, product_name, product_category,
quantity, unit_price). Spend = quantity × unit_price.
Data was provided by my training institute and is simulated.

## Method
1. Total spend per customer per category.
2. Pearson correlation between every pair of categories across customers.
3. Heatmap with a diverging colour scale, categories in business order.
4. Seed aisles: link category pairs with r ≥ 0.40 and take the connected
   groups, giving 4 starting aisles.
5. Floor planner: drag categories between aisles, drop on the empty lane to
   open a new aisle (empty aisles disappear), and watch the live
   togetherness score (see below).
6. Product search highlights a product's tile and names its aisle.

## How to check the togetherness score
The **Togetherness score** (0–100) is shown in the green header at the top
right of the floor planner. It measures how well the current aisle layout
matches how customers actually shop.

1. Open the planner. The starting layout scores **81**.
2. Drag a category card into another aisle, or drop it on the empty lane at
   the bottom to start a new aisle. On keyboard, use the card's "Move to"
   dropdown instead.
3. The score recalculates instantly after every move.
4. Compare: moving categories next to ones they correlate with raises the
   score; moving them next to unrelated ones lowers it.

**Formula:** for every pair of categories sharing an aisle, take their
Pearson correlation, average those values, then rescale from [-1, 1] to
[0, 100]. 100 means co-located categories are almost perfectly bought
together, 50 is neutral, 0 means never bought together. The score shows "—"
when no aisle holds two or more categories.

## Key findings
| Pair / cluster | r |
|---|---|
| Pasta ↔ Pasta Sauce | 0.96 |
| Milk / Bread / Eggs | 0.61 – 0.79 |
| Diapers / Wet wipes / Chocolates | 0.58 – 0.78 |
| Nachos ↔ Salsa | 0.48 |

## Assumptions and limitations
- Correlation is calculated on spend per customer, not per basket.
- Only 100 customers, so results are indicative, not conclusive.
- Correlation is not causation.
- Independent training project, not affiliated with or endorsed by Woolworths.
- The cover image is an illustration, not a photo of a real store.
