# Customer Segmentation & Revenue Concentration

Unsupervised segmentation of 2,212 retail customers using PCA and hierarchical
clustering, ending in a Tableau dashboard for non-technical stakeholders.

The headline result: **21.6% of customers generate 49.7% of revenue, while 49.6%
generate 10.1%.**

---

## Findings

| Segment | Customers | Revenue | Avg income | Parents | Campaigns accepted | Deals used |
|---|---|---|---|---|---|---|
| **Affluent non-parents** | 21.6% (478) | **49.7%** | 75,922 | **0.4%** | **0.75** | 1.13 |
| **Deal-driven families** | 28.8% (637) | 40.2% | 60,617 | **99.5%** | 0.31 | **3.53** |
| **Low-spend families** | **49.6%** (1,097) | 10.1% | 36,489 | 86.1% | 0.09 | 2.15 |

**Revenue is concentrated.** Half the customer base contributes a tenth of
revenue. The smallest segment contributes half.

**Campaigns and discounts attract opposite segments.** Affluent customers accept
2.4× more marketing campaigns while redeeming 3.1× fewer discounts; the family
segment does the reverse. These are two distinct levers, not one dial — a single
blanket promotion cannot serve both.

**Parenthood is close to a perfect binary split** (0.4% vs 99.5%), and it is the
sharpest separator in the model.

**Demographics carry almost no signal.** Age and education stay within
0.96–1.05× of the population mean across all three segments. What separates
customers is affluence, parenthood and channel behaviour — so targeting by age
bracket would be wasted effort here.

**One behavioural tell:** the segment that visits the website *most*
(1.19× average) buys through it *least* (0.25× average catalog orders). High
traffic, low conversion.

---

## Method

```
2,240 rows  ->  drop 24 missing incomes  ->  2,216
            ->  drop 4 outliers (age > 90, income > 600k)  ->  2,212

29 columns  ->  feature engineering  ->  23 model features
            ->  StandardScaler  ->  PCA (9 components, 80% variance)
            ->  AgglomerativeClustering, Ward linkage, k=3
```

Campaign-response columns (`AcceptedCmp1-5`, `Complain`, `Response`) are
deliberately **held out of the model**, so any campaign pattern found afterwards
is a genuine property of the segments rather than something built into them.

### Choosing the number of components

`n_components` was set by measurement, not by what fits in a 3D plot:

| Criterion | Components |
|---|---|
| 3D plottability | 3 → 55.7% variance |
| Kaiser rule (eigenvalue > 1) | 6 |
| **80% variance threshold** | **9 ← used** |
| 90% variance | 13 |

The model uses all 9 components; the 3D charts draw the first 3 and say so in
their titles. Three components of the full decomposition sit near 0% variance —
those are the exact linear dependencies introduced during feature engineering
(`Spent` = sum of the six product columns, `Children` = `Kidhome + Teenhome`,
`Family_Size` = `Living_With + Children + 1`), so the matrix's true rank is 20,
not 23.

### Choosing the number of clusters

| k | Silhouette (9 comp) | Dendrogram merge gap |
|---|---|---|
| 2 | 0.257 | 37.46 |
| **3** | **0.236** | **19.77 ← used** |
| 4 | 0.194 | 8.73 |

k=2 scores highest but yields too few segments to act on. k=3 is second on both
independent measures and contradicted by neither.

**The elbow method was computed and deliberately not relied on.** Inertia falls
monotonically by construction, so the "elbow" is a judgement call — and on this
smooth curve, 3, 4 and 5 are all arguable. Inertia is also a *KMeans* quantity;
`AgglomerativeClustering` has no such attribute, so choosing k from a KMeans
elbow and then fitting a hierarchical model borrows a diagnostic across
algorithms. Silhouette and merge distance are defined for the model actually
used.

---

## Honest limitations

Worth stating plainly, because they bound what the results support:

- **These are bands cut through a continuum, not naturally separated groups.**
  Silhouette peaks at k=2 and reaches only 0.236 at k=3 — real separation, but
  modest. The data is largely an affluence/spending gradient. The commercial
  split is stark; the statistical separation is moderate. Both are true.
- **20% of the variance is discarded** by the PCA step and is invisible to the
  clustering.
- **`Age` is computed against a hard-coded 2021**, not the current year. The
  column is named `Age (as of 2021)` throughout to keep this visible.
- **Cluster stability was not tested.** Bootstrap resampling to check how often
  the same customers co-cluster is the natural next step.
- **Two years of transactions, one snapshot.** No time dimension, so nothing
  here describes how customers move between segments.

---

## Repository layout

```
.
├── customer-segmentation-clustering.ipynb   the analysis, end to end
├── marketing_campaign.csv                   source data (2,240 x 29)
├── tableau_export/
│   ├── customer_segments.csv                2,212 x 38, one row per customer
│   └── segment_summary.csv                  3 rows, for the dashboard KPI tiles
├── .gitignore
└── README.md
```

---

## Running it

Requires **Python 3.12+** (developed on 3.14).

```bash
python -m venv mlenv
mlenv\Scripts\activate                      # Windows
# source mlenv/bin/activate                 # macOS / Linux

pip install pandas numpy matplotlib seaborn scikit-learn scipy ipykernel
```

Then run the notebook top to bottom. It takes roughly 3–4 minutes; the
component/cluster sweeps are the slow parts, fitting ~70 hierarchical models.

> **Note on `yellowbrick`:** the original notebook used it for the elbow plot.
> It imports `distutils`, removed from the standard library in Python 3.12, so
> it cannot import on any modern Python and has had no release since 2022. The
> elbow is written out by hand instead — no dependency, and the numbers are
> visible rather than hidden behind an automated knee marker.

---

## Dashboard

`tableau_export/customer_segments.csv` is the dashboard source. Two things are
deliberately reversed on export: label-encoded categories are restored to words
(a filter reading `Education: 2` is useless), and `Customer ID` — correctly
dropped before modelling — is restored so Tableau can count distinct customers
and join to other sources.

Segment colours, to be set by hand in Tableau so the dashboard and notebook tell
the same story:

| Segment | Hex |
|---|---|
| Affluent non-parents | `#1baf7a` |
| Deal-driven families | `#eb6834` |
| Low-spend families | `#2a78d6` |

These were validated for colourblind separation under simulated protanopia and
deuteranopia (worst pair ΔE 9.2 against a target of 8; ΔE 24.0 under normal
vision against a floor of 15). Red and magenta were tested as alternatives and
both failed — red against orange measured ΔE 7.1, effectively indistinguishable.
Every coloured sheet keeps a legend regardless: the aqua sits slightly below the
3:1 contrast bar, so colour must never be the sole carrier of identity.

---

## Provenance

Built on top of the public Kaggle notebook
[**Customer Segmentation: Clustering**](https://www.kaggle.com/code/karnikakapoor/customer-segmentation-clustering)
by **Karnika Kapoor**, using the
[**Customer Personality Analysis**](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)
dataset by **Akash Patel**. The original supplied the pipeline structure and
feature engineering.

This version is a substantial revision rather than a re-run. What changed:

| Area | Original | Here |
|---|---|---|
| PCA components | 3 (55.7% variance) | 9 (80%), chosen by Kaiser + variance threshold |
| Cluster count | 4, from a yellowbrick knee marker | 3, from silhouette + dendrogram |
| Cluster selection | KMeans elbow applied to a hierarchical model | diagnostics matched to the model used |
| `Customer_For` | nanoseconds (~6×10¹⁶), not days | `.dt.days` |
| `Education` encoding | alphabetical (implied Undergraduate > Postgraduate) | explicit ordinal order |
| Categorical detection | `dtypes == 'object'` — silently matches nothing on pandas 3.0 | `select_dtypes(exclude=...)` |
| Cluster labels | written into the PCA frame, contaminating re-runs | held in a separate Series |
| Correlation heatmap | categorical colormap on a signed quantity | diverging ramp, neutral midpoint, pinned to ±1 |
| Spend distribution | swarmplot over 2,212 points, silently dropping points | boxen plot + sampled strip |
| Profiling | 13 jointplots, each leaking a blank figure | 2 small-multiple grids + a ratio table |
| Conclusions | prose describing the author's own k=4 run | computed from this run |
