# Power BI Governance Control Center

I built this because enterprise Power BI work succeeds only when dashboards, security, refreshes, data models, and governance are managed together. The project models how BI teams can control trust, access, and report quality at scale.

![Power BI Governance Control Center dashboard](docs/images/dashboard.png)

## Why this exists

Enterprise BI teams need visibility into report health, workspace access, refresh reliability, data integrity, and governance exceptions.

## What is in the project

- A polished dashboard in `index.html`
- Modular UI/data files in `src/`
- Synthetic operating data in `data/synthetic_operating_data.csv`
- A screenshot captured from the rendered app in `docs/images/dashboard.png`

## Dashboard sections

- Governance pulse: refresh success, certified datasets, access exceptions, and data-quality flags.
- Workspace table: report owner, refresh status, security role, and remediation priority.
- Recommendation memo: Power BI service administration, lineage documentation, and governance actions.

## What the data says

The synthetic data shows refresh reliability is healthy, but access exceptions and undocumented lineage create governance risk.

Financial reporting workspaces require the most urgent certification because their dashboards drive recurring stakeholder decisions.

The strongest next move is to document dataset lineage before expanding workspace permissions.

## Output walkthrough

### Output 1: Executive pulse

The KPI cards summarize the current operating picture and highlight whether the team should trust, investigate, or act on the latest metrics.

### Output 2: Diagnostic table

The table converts raw operating signals into a ranked queue of risks, owners, and recommended next actions.

### Output 3: Analytical recommendations

The memo turns the analysis into specific business actions that can be discussed in a weekly review or stakeholder workshop.

## Run locally

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.
