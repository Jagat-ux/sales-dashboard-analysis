# 📊 Sales Dashboard Analysis

An end-to-end analysis of **9,993 order lines** (Jan 2020 – Dec 2023) across **793 customers** and **29 Indian states**, built from an interactive Excel dashboard plus a reproducible Python script.

> **Headline:** Sales grew 52% from 2020 to 2023 and profit grew 88%, but Furniture earns only a 2.5% margin and 19% of all order lines lose money.

## 🔑 KPIs

| Metric | Value |
|---|---|
| Total Sales | 2.30M |
| Total Profit | 286.4K |
| Profit Margin | 12.5% |
| Order lines | 9,993 |
| Customers | 793 |
| States | 29 |

*(The dataset does not specify a currency, so values are shown as plain units.)*

## 📈 Key Findings

1. **Healthy growth.** Sales: 484K (2020) → 733K (2023). Profit: 49.6K → 93.4K. Margin improved from 10.2% to 12.7%, peaking at 13.4% in 2022.
2. **Furniture is the profit leak.** It generates 742K in sales, close to Technology (836K), but only 18.5K profit (2.5% margin vs ~17% for the other two categories). 34% of Furniture order lines are loss-making.
3. **Three sub-categories lose money:** Tables (−17.7K), Bookcases (−3.5K) and Supplies (−1.2K). Copiers (37% margin), Paper (43%) and Accessories (25%) are the strongest.
4. **Geography is concentrated.** New Delhi and Bihar make up about 42% of sales. Bihar is the most profitable state (76.4K); New Delhi sells the most but at a 10.5% margin.
5. **Six states lose money overall:** Kerala, Himachal Pradesh, Goa, Chhattisgarh, Arunachal Pradesh and Haryana. Odisha is a standout: 4th in sales with a 24.9% margin.
6. **Strong seasonality.** September, November and December account for about 43% of annual sales in every year.
7. **Customer risk.** 155 of 793 customers (20%) are net unprofitable. 18.7% of order lines lose money, totalling −156K, which is more than half of total profit.
8. **A few products drive losses.** Cubify CubeX 3D Printers (−12.7K combined across two variants) and the Lexmark MX611dhe laser printer (−4.6K) are the biggest single-product drags. The Canon imageCLASS 2200 copier alone earns 25.2K.

## 💡 Recommendations

- Review pricing and discounting on **Tables and Bookcases**, and reconsider the Cubify 3D printer line.
- Investigate the **six loss-making states** (shipping cost, discounting, product mix) before investing more there.
- Lean into **Copiers, Paper and Accessories**, and replicate what works in **Bihar and Odisha**.
- Plan inventory and marketing around the **Sep / Nov / Dec peaks**.
- Flag the 155 unprofitable customers for pricing or terms review.


## 🛠️ Tools

Excel (dashboard, slicers, charts) 

## ⚠️ Data notes

- A state named **"West Meghalaya"** (1.2K sales) appears alongside "Meghalaya"; it is likely a labelling inconsistency and was kept as-is.
- No missing values or duplicate rows were found.
- Profit is used as given; discount data is not included, so causes of losses are hypotheses to test, not conclusions.
