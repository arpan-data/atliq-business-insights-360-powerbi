<div align="center">

<sub>ANALYTICS PORTFOLIO &nbsp; / &nbsp; BUSINESS INTELLIGENCE CASE STUDY</sub>

# Business Insights 360

**AtliQ Hardware · From business performance to better decisions**

Power BI &nbsp;·&nbsp; Power Query &nbsp;·&nbsp; DAX &nbsp;·&nbsp; Data Modeling

[**Explore live dashboard ↗**](https://app.powerbi.com/view?r=eyJrIjoiNmExYjkxZWMtOTc2Ni00ODc3LTk1N2EtMTEwYjI4M2Q3NGM1IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9&pageName=9a1701e9cb4e644b4c7f) &nbsp; | &nbsp; [**Read case study (PDF)**](./Business_Insights_360_Presentation.pdf) &nbsp; | &nbsp; [**Download slides (PPTX)**](./Business_Insights_360_Presentation.pptx)

[![Business Insights 360 executive dashboard — FY2022 estimated results](./screenshots/06-executive.webp)](https://app.powerbi.com/view?r=eyJrIjoiNmExYjkxZWMtOTc2Ni00ODc3LTk1N2EtMTEwYjI4M2Q3NGM1IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9&pageName=9a1701e9cb4e644b4c7f)

<sub>PORTFOLIO EDITION &nbsp; / &nbsp; 5 ANALYTICAL VIEWS &nbsp; / &nbsp; POWER BI SERVICE</sub>

</div>

---

## 01 / Executive brief

> **Revenue is growing. But is the business becoming more profitable?**

This guided business intelligence case study brings financial, commercial and supply chain reporting into one interactive Power BI report. Its purpose is to help stakeholders connect revenue growth with profitability, customer concentration, market share and demand-planning risk.

| Estimated net sales | Gross margin | Net profit margin | Forecast accuracy |
| :---: | :---: | :---: | :---: |
| **$3.74bn** | **38.1%** | **−13.98%** | **81.17%** |
| +353.5% vs LY | 36.49% LY | −6.63% LY | +0.96 pp vs LY |

*Snapshot: FY2022 Est. selected; all regions, customers and products; financial comparison set to last year. Forecast accuracy uses the available actual-demand periods, not a full year of realized demand. pp = percentage points.*

**Decision signal:** The estimated revenue increase is accompanied by a $522.42M net loss. Leadership should investigate the cost structure and profitability drivers, not evaluate performance on revenue growth alone.

## 02 / Insights that lead to decisions

| Business signal | Evidence from the report | Recommended next step |
| :--- | :--- | :--- |
| **Growth without profitability** | Gross margin of $1,422.88M is outweighed by $1,945.30M in operating expenses. | Break down operating expenses by market and product; investigate the largest cost drivers. |
| **Product economics** | Notebook generates $1,580.43M in estimated net sales, with a −14.06% net profit margin. | Review pricing, cost allocation and operating expenses for the segment. |
| **Commercial concentration** | Retailers contribute 71.53% of revenue; the top five customers contribute 38.2%. | Monitor channel dependency and customer profitability alongside revenue contribution. |
| **Demand-planning exceptions** | Forecast accuracy is 81.17% vs 80.21% LY, while Peripherals show −31.83% net error. | Prioritize forecast exceptions and verify stock availability before adjusting replenishment. |
| **Regional profitability** | North America shows 45.0% gross margin but −14.22% net profit margin. | Investigate operating expenses and the gap between gross and net profitability. |

These are case-study observations and proposed actions, not claims of implemented business impact.

## 03 / Explore the report

One report, five stakeholder perspectives and a central navigation page.

| View | Decision question | Analytical capabilities |
| :--- | :--- | :--- |
| [Finance](#finance-view) | Is growth profitable? | P&L, fiscal comparisons, net sales trends |
| [Sales](#sales-view) | Which customers and products drive performance? | Revenue and margin, tolerance parameter, scatter analysis |
| [Marketing](#marketing-view) | Where are the strongest product and market economics? | Segment and regional profitability, unit economics |
| [Supply Chain](#supply-chain-view) | Where are demand-planning risks concentrated? | Forecast accuracy, signed and absolute error, risk indicators |
| [Executive](#executive-view) | What deserves leadership attention? | KPI summary, market share, revenue mix, top contributors |

### Home view

A consistent entry point for all five business functions, with navigation icons, report information and project credits.

<details>
<summary><b>Open Home dashboard preview</b></summary>

![Home — navigation and project information](./screenshots/01-home.webp)

</details>

### Finance view

Follow revenue from gross sales through deductions, cost of goods sold and operating expenses to net profit. Compare performance against the selected benchmark.

<details>
<summary><b>Open Finance dashboard preview</b></summary>

![Finance — profit and loss statement, KPIs and trends](./screenshots/02-finance.webp)

</details>

### Sales view

Identify high-contribution customers and products, compare revenue with gross margin, and explore the performance scatter plot using the tolerance parameter.

<details>
<summary><b>Open Sales dashboard preview</b></summary>

![Sales — customer and product performance, scatter plot and sales breakdown](./screenshots/03-sales.webp)

</details>

### Marketing view

Examine profitability across product segments and geographic markets, and connect gross margin to net profit through the unit economics visuals.

<details>
<summary><b>Open Marketing dashboard preview</b></summary>

![Marketing — product and regional profitability, unit economics](./screenshots/04-marketing.webp)

</details>

### Supply Chain view

Monitor forecast accuracy, signed net error and absolute error. Use customer and product risk indicators to identify exceptions for investigation.

<details>
<summary><b>Open Supply Chain dashboard preview</b></summary>

![Supply Chain — forecast accuracy, net error and inventory risk indicators](./screenshots/05-supply-chain.webp)

</details>

### Executive view

Connect financial KPIs with market share, channel mix, customer concentration and business performance trends.

<details>
<summary><b>Open Executive dashboard preview</b></summary>

![Executive — consolidated KPIs, market share and revenue trends](./screenshots/06-executive.webp)

</details>

## 04 / Technical implementation

**Analytical workflow**

```text
Source data
    ↓
Power Query — preparation and transformation
    ↓
Fact & dimension model — relationships and filter context
    ↓
DAX — measures, KPIs and benchmark comparisons
    ↓
Power BI — interactive analytical views
    ↓
Power BI Service — published report
```

| Layer | Techniques demonstrated |
| :--- | :--- |
| Data preparation | Power Query transformations and reporting-ready tables |
| Semantic modeling | Fact and dimension relationships; fiscal, product, customer and market context |
| Financial analytics | P&L measures, gross and net margin, revenue contribution, benchmark variance |
| Supply chain analytics | Forecast accuracy, signed net error, absolute error and exception reporting |
| Interactive reporting | Slicers, drillable matrices, navigation, scatter plots, waterfall, ribbon and trend visuals |
| Report delivery | Consistent navy-and-teal interface, stakeholder-specific layouts, Power BI Service publishing |

### KPI interpretation

| Metric | Business meaning |
| :--- | :--- |
| Net sales | Revenue after applicable invoice deductions and discounts |
| Gross margin % | Gross margin relative to net sales |
| Net profit % | Net profit relative to net sales |
| Revenue contribution % | Share of net sales within the relevant reporting context |
| Forecast accuracy | How closely demand forecasts align with actual demand under the report's measure definition |
| Net error / absolute error | Signed forecast deviation / magnitude of forecast deviation |

These are business definitions, not verbatim DAX formulas. The repository documents the report outputs; the complete semantic model and source dataset are not included here.

## 05 / How to explore the analysis

1. Open the [interactive report](https://app.powerbi.com/view?r=eyJrIjoiNmExYjkxZWMtOTc2Ni00ODc3LTk1N2EtMTEwYjI4M2Q3NGM1IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9&pageName=9a1701e9cb4e644b4c7f) and select **Executive View**.
2. Select a fiscal year, then compare against the available benchmark options.
3. Drill into **Finance** or **Marketing** to investigate the profitability gap.
4. Explore **Sales** for customer and product contribution, then **Supply Chain** for forecast exceptions.
5. Return to the Executive View to connect findings across business functions.

**Reading notes:** FY2022 Est. includes estimates and must not be treated as fully realized annual results. BM means benchmark; LY means last year. EI (excess inventory) and OOS (out of stock) are report risk indicators, not independently verified stock counts. Currency is USD; check visual units before interpreting amounts.

## 06 / Project deliverables

| Resource | Purpose |
| :--- | :--- |
| [Live interactive dashboard ↗](https://app.powerbi.com/view?r=eyJrIjoiNmExYjkxZWMtOTc2Ni00ODc3LTk1N2EtMTEwYjI4M2Q3NGM1IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9&pageName=9a1701e9cb4e644b4c7f) | Explore the report in Power BI Service |
| [Case study · PDF](./Business_Insights_360_Presentation.pdf) | Shareable presentation |
| [Case study · PowerPoint](./Business_Insights_360_Presentation.pptx) | Editable presentation |
| [Dashboard gallery](./screenshots/) | Six redesigned report screenshots |

## 07 / About the project

**Arpan Das** · Data Analytics & Business Intelligence

This portfolio edition builds on the **Codebasics-guided AtliQ Hardware case study**. It showcases my work with the guided analytical workflow, report presentation, business interpretation and a redesigned visual interface. It is a training project, not a commercial client engagement.

[Portfolio ↗](https://arpan-data.github.io/) &nbsp; | &nbsp; [LinkedIn ↗](https://www.linkedin.com/in/arpan-das-785799379) &nbsp; | &nbsp; [GitHub ↗](https://github.com/arpan-data)

---

<div align="center">
<sub>BUSINESS INSIGHTS 360 &nbsp; / &nbsp; ARPAN DAS &nbsp; / &nbsp; ANALYTICS PORTFOLIO</sub>
</div>
