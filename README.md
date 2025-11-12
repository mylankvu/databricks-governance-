# Governed AI Analytics on Databricks

A portfolio case study showing how to design, secure, and deploy a governed analytics workflow using Databricks notebooks, Unity Catalog, and Jobs/Workflows. The work demonstrates least‑privilege access, masking, lineage, and a deployment path from exploratory notebooks to scheduled production runs.
This project originated from a Databricks course lab and was extended with additional policies, negative tests, and documentation for hiring‑manager review. Extensions are clearly labeled below.

## At‑a‑glance
- Problem: Enable analysts and AI assistants to answer business questions on governed data without exposing sensitive fields.
- Outcome: Row/column‑level protections with documented lineage and an automated refresh job; reviewers can audit access decisions and reproduce results.
- Artifacts: HTML notebooks for quick scanning, source code, screenshots of UC lineage/permissions, and a deployment job run.

## Highlights
- Unity Catalog RBAC with column masking and row filters on sensitive attributes, scoped to least privilege for agent and analyst personas.
- End‑to‑end lineage from raw to curated tables to support audit and impact analysis.
- Scheduled Job/Workflow orchestrating notebook execution and publishing refreshed outputs.
- Negative tests proving that restricted queries are denied while permitted paths succeed.
- Reproducibility: exportable HTML notebooks with captured outputs for no‑cluster review.

## Artifacts (Quick Links)
- Governance Notebook (HTML): Lab1_Governance.html, https://mylankvu.github.io/databricks-governance-/Lab1_Governance.html 
- Deployment Notebook (HTML): Lab3_Deployment.html, https://mylankvu.github.io/databricks-governance-/Lab3_Deployment.html.

## Repository Structure
- notebooks/: Databricks notebooks as .ipynb or .py (source format).
- exports/: HTML exports for quick viewing (e.g., Lab1_Governance.html, Lab3_Deployment.html).
- src/: Helper modules or SQL scripts used by notebooks.
- data/: Small synthetic samples for local runs; no sensitive data.

## How to Run

### Option A: In Databricks
1) Import notebooks from notebooks/ or drag‑drop the DBC/source into your workspace. 
2) Attach to a compatible cluster; configure a secret scope for any credentials used by data sources.
3) Run 00_setup → 10_governance to create catalogs/schemas/tables and apply grants, masks, and row filters.
4) Validate with the negative tests cell group to confirm blocked access works as intended. 
5) Run 20_deployment (or open the provided Job JSON) to register a Job/Workflow that executes the pipeline on a schedule.

### Option B: Local (for review only)
1) Open the HTML exports in exports/ to review results without a cluster. 

## Governance Design

- Policies: Column masking for direct identifiers; row filters by role/context; catalog‑level privileges for analyst and agent roles.
- Lineage: Demonstrates table‑to‑table dependencies from raw to curated layers for auditability and impact analysis.
- Tests: Positive/negative queries verifying policy behavior and logging outcomes for review.

## Deployment

- Orchestration: A Databricks Job triggers the pipeline notebooks in order, with retries and alerts configured. 
- Outputs: Refreshed tables in curated layer, regenerated metrics, and updated HTML exports for stakeholders.
- Reproducibility: Instructions and code are versioned; artifacts are exportable for non‑workspace reviewers. 

## Tech Stack

Databricks Notebooks, SQL, Python, Delta Lake, Unity Catalog, Jobs/Workflows.

## Data and Ethics

- All examples use synthetic/public data; never commit real credentials or secrets. 
- Screenshots are redacted; repository excludes tokens and tenant identifiers.

## License and Credits

- License: MIT
- Credits: Based on a Databricks course lab; extended for portfolio presentation with additional tests and documentation.
