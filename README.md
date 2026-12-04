# Euro Area Inflation Report

**Live report: https://noceraurelio.github.io/euro-area-inflation-report/** (last built 04 December 2026)

> This is a showcase repository: it contains the published report and a description of the data and methods. The source code (Python package, configuration, tests and the automated build) is **available on request** - LinkedIn: https://www.linkedin.com/in/aurelio-nocera/.

Automated monthly report on euro area HICP inflation: headline and core by country,
contributions by component, momentum (3m/3m and 6m annualised rates) and cross-country
dispersion. Python rewrite of my earlier R project Inflation-Report.

Output: one HTML page (the [report](https://noceraurelio.github.io/euro-area-inflation-report/)) with interactive Plotly charts, automatically
generated commentary and a table of contents. Sections:

1. **Key Numbers Euro Area** - six boxes (headline, core, services, non-energy industrial
   goods, energy, food) with the change on the previous month: a red ▲ when inflation rose,
   a green ▼ when it fell - and the euro area headline/core chart.
2. **Euro Area Country Breakdown** - table (click a country to open its decomposition in the
   annex), headline/core dot plot, heatmap, and dispersion charts from 2010.
3. **Contributions by Component** (official Eurostat contributions, euro area), followed by
   **sub-item heatmaps** for services, non-energy industrial goods, energy and food, alcohol &
   tobacco: up to 30 COICOP 2018 items per component (largest weights), annual rates over the
   last 24 months, with a sentence naming the largest upward and downward contributors. Items are
   assigned to components by their code and description (Eurostat does not publish the
   membership); the page reports how much of each component's official weight is covered, and
   `subitems.overrides` in `config.yaml` corrects any item.
4. **Momentum by Component** (3m/3m and 6m annualised rates).
5. **Inflation Expectations** - consumers (ECB Consumer Expectations Survey), consumers (European
   Commission survey) and longer-term expectations (SPF, and consumers 5 years ahead), as in the EU Macro
   Storyboard.
6. **Wage Dynamics** - negotiated wages (ECB indicator and wage tracker, as in the Storyboard); compensation per
   employee and per hour from the quarterly national accounts against HICP inflation; unit labour costs split
   into compensation and productivity; real wage growth (compensation and negotiated wages deflated by the HICP);
   and the real wage level since 2019 Q4 (= 100) for the euro area and the five largest countries. Series keys:
   ECB `MNA.Q.Y.{I9,DE,...}.W2.S1.S1._Z.{COM_PS,COM_HW,ULC_PS}._Z._T._Z.IX.{V,D}.N` and
   `MNA.Q.Y.I9.W0.S1.S1._Z.LPR_PS._Z._T._Z.IX.LR.N`, deflated by `HICP.M.{area}.N.000000.4D0.INX`.
7. **Industrial Producer Prices** - euro area main industrial groupings and a country table.
8. **Annex: Country Decompositions** - contributions of the four components to each
   country's headline inflation; hovering the headline line also shows core. It can be published with GitHub Pages and
rebuilt automatically by the included GitHub Actions workflow.

## Improvements over the original R version

| Topic | R version | Python version |
|---|---|---|
| ECB data | `ICP` dataset (discontinued by the ECB on 4 Feb 2026) | new `HICP` dataset (`HICP.M.U2.Y.SERV00.4F0.INX` ...) |
| Euro area | 20 countries, Greece coded `EL` in ECB calls | 21 countries incl. Bulgaria; ECB code `GR` |
| Momentum | `4 * (x_t / x_{t-3} - 1)` - simple, point-to-point | true 3m/3m SAAR on 3-month averages, plus 6m SAAR |
| Goods | used the NEIG code `IGXE00` | `GOODS0` for goods, `IGXE00` for non-energy industrial goods |
| Text | numbers typed by hand ("The December reading is 2.4%") | generated from the data at every run |
| Country table | mislabelled columns, euro area row bolded by position (`i = 5`) | labelled with the actual months, euro area highlighted by name |
| New charts | - | headline/core dot plot, country x month heatmap, dispersion band, share of countries above 2 %, momentum heatmap |
| File size | > 5 MB, cannot be previewed on GitHub | ~0.2 MB (Plotly loaded from CDN; `plotlyjs: inline` for offline use) |
| Configuration | hard-coded in the script | `config.yaml` |
| Tests | - | `pytest` (formulas, parsers, an offline end-to-end build) |

## Data sources

| Block | Provider | Series / dataset |
|---|---|---|
| Headline annual rates, all countries | ECB Data Portal | `HICP.M.{U2+AT+...}.N.000000.4D0.ANR` |
| Core annual rates (excl. energy, food, alcohol & tobacco) | ECB Data Portal | `HICP.M.{...}.N.XEF000.4D0.ANR` |
| Seasonally adjusted indices (momentum) | ECB Data Portal | `HICP.M.U2.Y.{000000, XEF000, SERV00, IGXE00, GOODS0, FOOD00, NRGY00}.4F0.INX` |
| Euro area annual rates for the boxes | ECB Data Portal | `HICP.M.U2.N.{000000+XEF000+SERV00+IGXE00+NRGY00+FOOD00}.4D0.ANR` |
| Country decompositions | ECB Data Portal | `HICP.M.{areas}.N.{items}.4D0.INX`, weights `HICP.A.{areas}.N.{items}.4D0.INW` |
| Contributions to euro area inflation | Eurostat | `prc_hicp_ctr` (falls back to `prc_hicp_ctrb`) |
| Industrial producer prices, domestic market | Eurostat | `sts_inppd_m`, unit `PCH_SM`, `MIG_ING`, `MIG_NRG`, `MIG_CAG`, `MIG_DCOG`, `MIG_NDCOG`, `B-E36`, `B-E36_X_MIG_NRG` |

* ECB HICP dataset: https://data.ecb.europa.eu/data/datasets/HICP
* ECB API documentation: https://data.ecb.europa.eu/help/api/data
* Eurostat HICP methodology (ECOICOP version 2 from January 2026): https://ec.europa.eu/eurostat/web/hicp/information-data

If a series is not available (for example a seasonally adjusted component the ECB does
not publish), the report logs a warning and skips that chart instead of failing.



## How the country decompositions are computed

Eurostat publishes official contributions only for the euro area. For each country the
report computes them from published component indices (`HICP.M.<area>.N.<item>.4D0.INX`)
and annual item weights (`HICP.A.<area>.N.<item>.4D0.INW`) with the exact decomposition of an
annually chain-linked index with a December overlap (Ribe, 1999) - see `inflation/decomp.py`.
The contributions add up to the annual rate of the all-items index; the report prints the
largest gap to the published rate (it comes only from rounding of published indices).
`tests/test_report.py` checks that the formula is exact on a chain-linked test index.

## Definitions

* **Year-on-year**: `100 * (x_t / x_{t-12} - 1)`
* **3m/3m SAAR** (momentum): `100 * ((mean(x_t, x_{t-1}, x_{t-2}) / mean(x_{t-3}, x_{t-4}, x_{t-5}))^4 - 1)` on seasonally adjusted indices
* **6m SAAR**: `100 * ((x_t / x_{t-6})^2 - 1)`
* **Core**: HICP excluding energy, food, alcohol and tobacco (`XEF000`)

## Code and reproducibility

* Python 3 - pandas, Plotly, Jinja2, requests; data pulled from official APIs at every build, with a disk cache and retries.
* Everything configurable from a YAML file (countries, series, titles, charts) - no hard-coded dates or numbers.
* Offline demo mode with synthetic data (clearly watermarked), a pytest suite (formulas, API parsers, end-to-end build) and a GitHub Actions workflow, in the code repository, for scheduled rebuilds.
* Shared toolkit across all my reports: one data layer, one chart style (colour-blind-safe palette), one HTML report engine.

Full code available on request - LinkedIn: https://www.linkedin.com/in/aurelio-nocera/.
