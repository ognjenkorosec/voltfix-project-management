# VoltFix — Project Management Toolbox

A complete project-management case study for **VoltFix**, a planned mobile repair service for electric scooters and e-bikes in Belgrade, Serbia. The project goes from business idea to financial evaluation in one interlinked Excel workbook. It was built as a student team project for the Project Management course at the Faculty of Economics, University of Belgrade (2026).

> **The idea:** when an e-scooter breaks down, the owner has to carry it to a repair shop and wait for days. VoltFix comes to the customer with a van fitted out as a mobile workshop. Larger repairs, such as battery replacement, are done in a small base workshop. The service targets private riders (B2C) and companies running scooter fleets (B2B: rental and delivery companies).

## Key results

| Metric | Value |
|---|---|
| Preparation period | 106 days (1 Feb – 17 May 2027) |
| Activities / critical activities | 18 / 7 |
| Critical path | Business plan → Financing → Van purchase → Van fit-out → Branding → Trial run → Opening |
| PERT expected duration | ≈ 111 days (σ ≈ 7.5 days; P(on time) ≈ 24%) |
| Total budget | €41,558 (€37,780 + 10% contingency) |
| Discount rate / horizon | 12% / 6 years |
| NPV | ≈ €115,900 |
| IRR | ≈ 53.8% |
| Profitability index | ≈ 3.79 |
| Payback / discounted payback | ≈ 2.7 / 3.1 years |
| Scenario NPV (pessimistic / base / optimistic) | ≈ −€37,600 / €115,900 / €230,400 |
| Monte Carlo (1,000 iterations) | P(NPV < 0) typically below 3% |
| Highest risk (FMEA) | Lower-than-expected demand, RPN 45 |

## Workbook structure

`PM-Toolbox_2026_VoltFix_EN.xlsx` has one sheet per tool. The tools are linked: WBS codes are reused in the schedule, RACI matrix and budget; the total budget becomes the initial investment in the financial model; the financial model drives the scenarios and the Monte Carlo simulation; and the final report pulls its figures from all of them.

| # | Sheet | What it contains |
|---|---|---|
| — | **Cover** | Project overview, team, contents and division of work |
| 1 | **Business Model Canvas** | The 9 building blocks of the business model |
| 2 | **Project Charter** | Objectives (time, cost, performance), deliverables, milestones, constraints, authority |
| 3 | **Stakeholders** | Register of 12 stakeholders, engagement strategies, power/interest matrix |
| 4 | **WBS** | Work breakdown structure: 5 components, up to 4 levels |
| 5 | **Schedule** | Gantt chart, critical path (CPM), total and free float, PERT analysis |
| 6 | **RACI** | Responsibility matrix for all 18 activities |
| 7 | **Budget** | Bottom-up budget by WBS code, overhead, marketing, contingency reserve |
| 8 | **Risk Register** | 15 risks scored with FMEA (probability × impact × detection = RPN), risk matrix |
| 9 | **Financial Model** | Assumptions book, 6-year cash flows, NPV, IRR, PI, PP, DPP |
| 10 | **Scenarios and MC** | Pessimistic / base / optimistic scenarios, Monte Carlo results and NPV histogram |
| 11 | **Final Report** | Planned vs. expected, key indicators, lessons learned |
| — | **MC Simulation** | The 1,000 Monte Carlo iterations behind sheet 10 |

Input cells (assumptions) are cream; calculated cells are grey.

## Methods used

- **Planning:** Business Model Canvas, project charter, stakeholder power/interest analysis, WBS, RACI
- **Scheduling:** Critical Path Method (forward and backward pass, total and free float) and PERT (TE = (a + 4m + b) / 6, σ² = ((b − a) / 6)², Z-score)
- **Budgeting:** bottom-up estimate per work package, with a 10% contingency reserve
- **Risk:** FMEA scoring with RPN and a probability/impact matrix
- **Financial evaluation:** discounted cash flow with corporate tax (15%), depreciation and working capital; NPV, IRR, profitability index, simple and discounted payback
- **Uncertainty:** scenario analysis, and a Monte Carlo simulation that varies 5 key variables with `NORMINV(RAND(), 1, σ)`

## How to use

1. Open the workbook in Microsoft Excel (or LibreOffice Calc). If Excel opens it in Protected View, click **Enable Editing** so the formulas recalculate.
2. Change any input (cream) cell, such as the price per job, the number of jobs or the discount rate. Every dependent sheet updates automatically.
3. Press **F9** to run a new Monte Carlo simulation. Its results change slightly on every run, because it uses random numbers.

## Notes

- This is an academic planning exercise. Prices, costs and demand are the team's estimates based on approximate market values, not verified quotes.
- The structure follows the course's *PM-Toolbox 2026* template.

## Authors

- **Nikola Stanimirović** — sponsor role; business model, budget, financial model, scenarios & Monte Carlo, final report
- **Ognjen Korošec** — project manager role; charter, stakeholders, WBS, schedule, RACI, risk register
