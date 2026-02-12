# NetSuite Reporting Plan: Territory Budget Usage + Product Economics

This plan is designed to help you build two connected report layers in NetSuite:

1. **COGS rollup report** (finished good -> BOM components -> rolled cost)
2. **Contribution / margin waterfall** (price - COGS - budgeted expenses by territory)

---

## 1) Data model you need first

Before building reports, align these core dimensions:

- **Item / SKU**: finished goods and components
- **Brand**: both budgets and expense transactions are assigned here
- **Sales Territory**: where you want final reporting
- **Accounting Period**: month/quarter/year alignment for budgets and expenses

### Key requirement: Brand -> Territory bridge

Because budgets and spend are captured at **brand** but reporting target is **territory**, you need an allocation bridge table.

Use one of these allocation methods (pick one and keep it consistent):

- **Sales mix allocation**: allocate brand expenses to territories by each territory's % of brand revenue
- **Unit mix allocation**: allocate by each territory's % of brand units sold
- **Fixed rules**: static percentage splits by brand/territory

A simple bridge structure:

- `period`
- `brand`
- `territory`
- `allocation_pct` (sums to 100% by period+brand)

You can store this in:

- a custom record in NetSuite,
- or a controlled CSV import table used downstream in BI.

---

## 2) Report #1: Finished goods with rolled BOM COGS

Goal: flat report with each finished good, its components, and rolled cost.

## NetSuite objects to use

- **Items** (finished good + component)
- **BOM / BOM Revision**
- **BOM Revision Component**
- **Item cost fields** (average/standard/last purchase depending on your policy)

## Output columns

Minimum recommended output:

- Finished Good SKU
- Finished Good Name
- BOM Revision
- Component SKU
- Component Description
- Component Qty per FG
- Component Unit Cost
- Extended Component Cost (`qty * unit_cost`)
- Rolled COGS per FG (sum of extended component costs)

## Build approach

### Option A: SuiteAnalytics Workbook (fastest)

1. Create dataset with BOM/BOM revision/component joins.
2. Join component item cost field.
3. Create formula for extended component cost.
4. Group by finished good and sum extended cost for rolled COGS.
5. Add detail table for component-level breakdown.

### Option B: SuiteQL dataset (best for repeatability)

Use SuiteQL via SuiteAnalytics Connect / SuiteScript query. Example pattern:

```sql
SELECT
  fg.itemid                                 AS finished_good_sku,
  fg.displayname                            AS finished_good_name,
  br.name                                   AS bom_revision,
  c.itemid                                  AS component_sku,
  c.displayname                             AS component_name,
  brc.bomquantity                           AS component_qty,
  NVL(c.averagecost, 0)                     AS component_unit_cost,
  (brc.bomquantity * NVL(c.averagecost, 0)) AS extended_component_cost
FROM bomrevisioncomponent brc
JOIN bomrevision br ON br.id = brc.bomrevision
JOIN item c ON c.id = brc.item
JOIN bom b ON b.id = br.bom
JOIN item fg ON fg.id = b.assembly
WHERE fg.itemtype = 'Assembly';
```

Then aggregate by finished good:

```sql
SELECT
  finished_good_sku,
  finished_good_name,
  SUM(extended_component_cost) AS rolled_cogs
FROM (
  -- detail query above
)
GROUP BY finished_good_sku, finished_good_name;
```

> Note: table/field names can vary by account features and release. Validate names in your NetSuite schema browser or SuiteAnalytics Connect metadata.

---

## 3) Budget usage by territory (from brand-level budgets and bills)

Goal: determine budget used by territory when source records are at brand level.

## Inputs

- Budget amount by period + brand (budget records)
- Actual spend by period + brand (vendor bills, journals, etc.)
- Brand -> territory allocation bridge

## Transform logic

For each `period + brand + territory`:

- `allocated_budget = brand_budget * allocation_pct`
- `allocated_actual = brand_actual * allocation_pct`
- `budget_remaining = allocated_budget - allocated_actual`
- `budget_used_pct = allocated_actual / allocated_budget` (guard divide-by-zero)

## Suggested report columns

- Period
- Brand
- Territory
- Allocated Budget
- Allocated Actual
- Remaining
- Used %

## Control checks

- Allocation % by period+brand must sum to 100%
- Sum allocated budget across territories = source brand budget
- Sum allocated actual across territories = source brand actual

---

## 4) Report #2: Price -> COGS -> Expense waterfall

Goal: start from selling price and deduct COGS and allocated budget expenses.

## Grain recommendation

Build at `period + territory + finished_good` (or brand if SKU-level margins are too noisy).

## Core formulas

- `Net Sales`
- `COGS` (from rolled COGS * units sold, or transactional COGS if preferred)
- `Gross Margin = Net Sales - COGS`
- `Allocated Budget Expense` (from budget usage model)
- `Contribution Margin = Gross Margin - Allocated Budget Expense`
- `Contribution % = Contribution Margin / Net Sales`

## Example waterfall fields

1. Net Sales
2. Less: COGS
3. = Gross Margin
4. Less: Trade/Marketing/Other Budget Spend (allocated)
5. = Contribution Margin

---

## 5) Recommended implementation sequence

1. **Lock costing policy** (average vs standard vs other).
2. Build and validate **BOM rolled COGS report**.
3. Build **brand budget vs brand actual** report.
4. Build **brand -> territory allocation bridge** and controls.
5. Publish **territory budget usage report**.
6. Merge sales + COGS + allocated expenses into **waterfall report**.
7. Add monthly close QA checks.

---

## 6) Practical NetSuite tips

- If BOM revisions are date-effective, ensure reporting picks the active revision by period.
- If multi-subsidiary or multi-currency is enabled, normalize currency before margin reporting.
- Keep one authoritative mapping for Brand and Territory (avoid free-text drift).
- For historical consistency, snapshot allocation percentages each period.

---

## 7) What to build first this week

- Deliverable A: finished goods/component/rolled COGS flat file.
- Deliverable B: brand budget vs actual by period.
- Deliverable C: allocated territory budget usage.
- Deliverable D: price-to-contribution waterfall by territory.

This gives you a clean progression from product cost to true territory-level profitability.
