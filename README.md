# H&M Season 5 — Operations Analytics Dashboard

An interactive Power BI portfolio project exploring H&M Season 5 order, product, supplier, production-origin and logistics data.

## Project objective

Turn operational order data into a navigable report that helps a business user review:
- Overall order and quantity performance
- Brand, product-type and product-level contribution
- Production-country and supplier-level distribution
- Logistics / mode-of-transport and channel patterns
- Detailed order records for validation and follow-up

## Report pages

| Page | What it covers |
|---|---|
| Executive Overview | KPI cards for total orders, brands, suppliers and quantity; brand/channel views; interactive filters |
| Product Performance | Quantity by brand and product type, plus product-level detail |
| Production & Supplier Analysis | Quantity by production country and supplier, with brand and product filters |
| Logistics & Fulfilment | Order distribution by mode of transport and channel; OPD/order and quantity detail |
| Order-Level Detail | Detailed order table for drill-down, review and operational validation |

## Data model: fields visible in the report

The report visuals reference the `Orders` table and the following columns:
`Order`, `Brand`, `Product Name`, `Product Type`, `SU Name`, `Country of Production`,
`Quantity`, `OPD`, `TOD`, `MoT`, and `Channel`.

The report also references these existing measures:
- `Total order`
- `Total Brand`
- `total suppliers`
- `Total Quantity`
- `Avg Quantity per order`

Measure definitions and business rules should be reviewed in Power BI Desktop before extending the model. This README intentionally documents the names used by the report and does not assume formulas that cannot be verified from the report metadata.

## Interactivity

Slicers are provided for dimensions including brand, channel, product type, country of production and mode of transport (availability varies by page). Selecting a slicer filters the related visuals on that page.

## Tools and skills demonstrated

- Microsoft Power BI
- Data modelling and KPI presentation
- Interactive report design and slicer-based exploration
- Product, supplier, production-origin and logistics analysis
- Operational detail review

## How to open

1. Download `HM_Season_5_Operations_Analytics.pbix`.
2. Open it in **Power BI Desktop**.
3. If Power BI prompts for data-source credentials or a refresh, review the source settings before refreshing.
4. Use the page tabs and slicers to explore the report.

## Repository structure

```text
.
├── HM_Season_5_Operations_Analytics.pbix
└── README.md
```

## Portfolio note

This is an analytics/reporting project, not a claim of production deployment or business impact. Add verified screenshots, data-source details, and any independently validated findings before presenting quantified outcomes in a CV or interview.

---
**Project:** H&M Season 5 Operations Analytics  
**Artifact:** Power BI report (`.pbix`)
