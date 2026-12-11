# lse-grid-clustering-boruta-psa-ks-div
Trend-following backtests on LSE CFD data with FTMO-style costs, swap and dividends. Template 1: grid search with parameter clustering. Template 2: Boruta feature selection, OR-ensembles and a neighbour-robustness (PSA) filter. 3EMA kill switch.
## Where to look (for Rick. That's what you asked me to see)

**3EMA logic and kill switch (two separate versions: close below EMA50, and EMA50 below EMA200)**
- Template 1: CELL 2 (kill switch lengths), CELL 6 (signals: 3EMA entry/exit rules and kill switch), CELL 8 (3EMA ordering constraint on the parameters).
- Template 2: CELL 6 (signals: same logic), CELL 7 (check of the kill switch on the Template 1 table), CELL 11 (the two versions are never in the same ensemble).

**Boruta feature selection (Template 2)**
- CELL 8: construction of the features.
- CELL 9: Boruta with circular-shift shadows and two seeds per asset.
- CELL 10: Boruta report.

**PSA constraint and choice of the ensemble (Template 2)**
- CELL 12: OR-ensemble search.
- CELL 14: PSA as a hard constraint.
