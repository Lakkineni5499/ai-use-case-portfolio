# Which AI Ideas Should We Fund?

A company has €500,000 for AI and 15 ideas, but no clear way to choose.
This project shows how I would decide.

**Simulated case:** Falkental Pumpen GmbH is an invented company.
All amounts are estimates.

## What I did
1. Collected 15 ideas and removed 3 that do not need AI
2. Scored 12 ideas on business value, strategic fit, feasibility,
   data readiness and low cost
3. Set clear rules for Start, Pilot and Hold
4. Calculated cost, gain and payback
5. Tested other weights, and what happens if the gain is only half
6. Compared the risk levels from two AI tools with my own

## Result
| Idea | Decision | First-year cost | Payback |
|---|---|---|---|
| Contract review | Pilot now | €75,000 | 8.0 months |
| Inventory optimisation | Pilot now | €140,000 | 8.4 months |
| Predictive maintenance | Money reserved | €190,000 | 12.9 months |

**What the €215,000 in the slides means:** it is the full first-year
cost of the two pilots (set-up plus one year of running), not only the
cost of a short test. I did not calculate a separate test budget.

€95,000 stays free. The highest score did not win: the Employee
knowledge assistant has 3.95 points, but brings too little value.

## AI evaluation
I set a risk level for 12 ideas and then asked Copilot and Gemini
to do the same.

| Tool | Same risk level as mine | Agreement |
|---|---|---|
| Copilot | 7 of 12 | 58% |
| Gemini | 9 of 12 | 75% |

What I learned:
- My levels overlapped, so they need clearer definitions
- My prompt asked about mistakes, but not about the data the AI uses
- A person must make the final risk decision

This was a small test. It shows agreement with my view, not accuracy.

## How the rules changed
After the first totals, I refined the framework with two Hold rules:
data readiness below 3, or business value below 3. Without them, a
cheap and easy idea with little value would have come first.

## Sources
- Labour cost, €45 an hour:
  [Destatis, 2025](https://www.destatis.de/DE/Presse/Pressemitteilungen/2026/04/PD26_148_624.html)
- Cost of keeping stock, 20% (source says 20% to 30%):
  [NetSuite](https://www.netsuite.com/portal/resource/articles/inventory-management/inventory-carrying-costs.shtml)
- 15% less downtime:
  [NIST](https://www.nist.gov/el/applied-economics-office/manufacturing-machinery-maintenance)

All other numbers are my own assumptions.

## Files
- Excel: scores, rules and calculations
- Power BI: ranking, gain and cost
- Slides (PDF): recommendation for management
- [Figma prototype](https://www.figma.com/proto/v7lAORAxhfSIn9R7PkNIPW/AI-Portfolio-Dashboard?node-id=2-2&starting-point-node-id=2%3A2&scaling=scale-down)

## Limits
I scored the ideas alone. In a real company, I would score them
together with the departments and use real data.

## Use of AI
I used Claude for guidance, draft texts and checks.
The scores and decisions are my own.