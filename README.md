# iCMS Scheme Level Summary View

Single page, self contained dashboard for circle level channel incentive planning.
No backend, no build step, no dependencies to install. One HTML file.

## What it does

Works out how much incentive money the circle will spend across 14 schemes, turns that
into a cost per subscriber, and compares it against the approved budget. It does this
twice, once for the initial plan and once for where the month is actually heading.

## Layout

Column blocks, left to right, all sharing the same 14 scheme rows.

| Block | Purpose |
|---|---|
| Month Initial Projections | Your plan. You type volume, eligible share and rate |
| Month Actual Projections | Same formulas. Volume and rate come from iCMS |
| Actual | Rupee rate each fleet is really earning per scheme |
| Max | Top slab each fleet could earn per scheme |

## Formulas

```
Eligible Gross/MNP      = Gross/MNP per Scheme / Eligible %
Rs Mn                   = Rate/Eligible Sub * Eligible Gross/MNP
Rs/Sub this Scheme      = Rs Mn / Gross/MNP per Scheme
Rs/Sub for Circle       = Rs Mn / Projected Gross/MNP
Projected Gross/MNP     = sum of Gross/MNP across all 14 rows
Within or Over Budget   = Total Rs/Sub for Circle - Approved Budget
Benchmark gap           = Fleet column total - Benchmark
Utilisation             = Actual column total / Max column total
```

## Derived volumes

Three volumes follow from other rows and cascade automatically.

```
Overall MNP Booster 3 = Overall MNP Monthly - Booster 1 - Booster 2
FR 399 CC             = Control Channel MNP * 99% * 90%
FR 399 GT             = GT MNP * 50%
```

Type in these cells to override. Clear the cell to restore the formula.

## Conditional formatting

The theme is plain white. Colour appears only where a value needs attention.

| Cell | Rule |
|---|---|
| Within or Over the Budget | Red when over, green when inside |
| Rs Mn, actual block | Red above 5% over plan, green below 5% under plan |
| Rs/Sub for Circle | Red above 12% share of circle cost, amber 8 to 12% |
| Benchmark gap | Red when the fleet total sits below benchmark |
| Utilisation | Red above 85%, amber 70 to 85% |

## Known behaviour, carried over from the source Excel

- Projected Gross/MNP is a straight sum, so boosters and FR 399 volumes are counted
  more than once. The denominator is gross and not de duplicated.
- Eligible Gross is a divide, so a lower eligible share raises the spend.
- Booster 2 and Booster 3, marked excl., are left out of the fleet column totals
  to stop double counting the overlapping periods.

## Loading a different month

Every starting value sits in one object named `SEED` at the top of the script.
Change that object and the dashboard reloads on it. When iCMS feeds the blue
fields through an API, that is the only place to wire it in.

## Buttons

| Button | Does |
|---|---|
| Hide descriptions | Collapses the scheme details column |
| Export to Excel | Downloads the grid with current values |
| Print | Clean layout for screenshots into review decks |
| Reset | Restores the loaded seed values |

## Browser support

Any modern browser. Chart.js and SheetJS load from a CDN, so the first open
needs an internet connection.
