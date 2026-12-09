# End-to-End Prospecting Workflow Walkthrough

A complete visual walkthrough of the **Account-First & Multi-Thread B2B Prospecting Swarm** — from initial Ideal Customer Profile (ICP) generation and user preference calibration through company suitability scoring, intelligence dossier generation, 3-tier stakeholder mapping, and live-call Google Sheets synchronization.

> All walkthrough examples below use safe, anonymized demo datasets (`CloudMetric AI`, `DataMesh Labs`, `FlowStream`) from [`examples/`](../examples/).

---

## Workflow Architecture Overview

```mermaid
flowchart LR
    S1["1. ICP Generation<br/>icp_framework.md"] --> S2["2. Preferences & Gate<br/>verify_no_secrets.py"]
    S2 --> S3["3. Company Suitability<br/>analyze_company_suitability()"]
    S3 -->|"Score >= 8.0"| S4["4. Account Dossier<br/>company_dossier_template.md"]
    S3 -->|"Score < 8.0"| X["Disqualified<br/>(0 Contact Credits Spent)"]
    S4 --> S5["5. 3-Tier Swarm Ladder<br/>prospecting_swarm.py"]
    S5 --> S6["6. Live-Call Output<br/>sheets_logger.py + gslides"]
```

---

## Stage 1: ICP Generation & Apollo Filter Translation

**Tools & Templates**: [`templates/icp_framework.md`](../templates/icp_framework.md) · [`examples/sample_icp.md`](../examples/sample_icp.md) · [`examples/sample_icp.json`](../examples/sample_icp.json)

The workflow begins by deconstructing the product or service into its core value wedge and 6-dimension targeting boundaries (Firmographics, Technographics, Buyer Personas, Buying Signals), then automatically translating those criteria into structured Apollo search filter arrays (`person_titles`, `person_seniorities`, `organization_num_employees_ranges`, `organization_locations`, `q_organization_keyword_tags`).

![Stage 1 - ICP Generation and Apollo Filter Translation](screenshots/01_icp_generation.png)

---

## Stage 2: Preference Selection & Credential Security Gate

**Tools & Scripts**: [`scripts/setup_env.py`](../scripts/setup_env.py) · [`scripts/verify_no_secrets.py`](../scripts/verify_no_secrets.py) · [`AGENTS.md`](../AGENTS.md)

Before querying any external API or consuming Apollo credits, the operator calibrates run preferences (target verticals, headcount range, 3-tier ladder depth, fit threshold `>= 8.0`, and sync targets) and passes two mandatory safety gates:
1. **Pre-Flight Secret Scan**: `python scripts/verify_no_secrets.py` verifies `.gitignore` exclusions and ensures zero credentials or PII leak into version control.
2. **Masked Key Confirmation Gate**: Prompts the user to confirm or rotate the active masked Apollo API key (`[MASKED_ACTIVE_KEY]`) prior to execution.

![Stage 2 - Preference Selection and Credential Security Gate](screenshots/02_preference_selection_gate.png)

---

## Stage 3: Company-First Discovery & Suitability Gate

**Tools & Modules**: [`scripts/apollo_client.py`](../scripts/apollo_client.py) (`enrich_organization`) · [`scripts/prospecting_workflow.py`](../scripts/prospecting_workflow.py) (`analyze_company_suitability`) · [`templates/account_fit_framework.md`](../templates/account_fit_framework.md)

Instead of scraping random contacts, the engine qualifies organizations first using Apollo firmographic and technographic telemetry (6m/12m headcount velocity, funding signals, and installed tech stack). Each account is scored on a `1.0–10.0` rubric:
- **8.0–10.0 (Tier 1 Bullseye)**: Proceed to Dossier Generation and 3-Tier Stakeholder Mapping.
- **< 8.0**: Filtered out immediately before spending individual contact credits.

![Stage 3 - Company-First Discovery and Suitability Gate](screenshots/03_company_discovery_scoring.png)

---

## Stage 4: Deep Company Intelligence Dossier Generation

**Tools & Templates**: [`scripts/prospecting_workflow.py`](../scripts/prospecting_workflow.py) (`generate_company_dossier_markdown`) · [`templates/company_dossier_template.md`](../templates/company_dossier_template.md) · [`examples/dossiers/sample_company_dossier.md`](../examples/dossiers/sample_company_dossier.md)

Every qualified account receives a centralized Markdown intelligence dossier (`dossiers/dossier_<company_slug>.md`) capturing its Executive Snapshot, Quantified Economic Wedge (e.g., `$180k/yr` compute savings), Multi-Thread Playbook preview, and a Live-Call Objection Cheat Sheet.

![Stage 4 - Deep Company Intelligence Dossier Generation](screenshots/04_company_dossier_generation.png)

---

## Stage 5: 3-Tier Multi-Thread Ladder & Swarm Personalization

**Tools & Workflows**: [`scripts/prospecting_workflow.py`](../scripts/prospecting_workflow.py) (`build_multi_thread_ladder`) · [`workflows/prospecting_swarm.py`](../workflows/prospecting_swarm.py) · [`templates/multi_thread_matrix.md`](../templates/multi_thread_matrix.md) · [`templates/outreach_framework.md`](../templates/outreach_framework.md)

Concurrent `research_worker` and `copywriter_worker` swarm agents map a staggered 3-tier organizational ladder inside each qualified account:
- **Tier 1 — Managers / Lead ICs**: Ground-truth operational inquiry (Week 1 warm-up).
- **Tier 2 — Directors / Heads of Function**: Operational leverage & internal champion business case (Week 2).
- **Tier 3 — VPs / CXOs**: Gross margin protection & executive ROI briefing (Week 3).

![Stage 5 - 3-Tier Multi-Thread Ladder and Swarm Personalization](screenshots/05_multithread_swarm_ladder.png)

---

## Stage 6: Live-Call Google Sheet (17 Columns) & Output Sync

**Tools & Exporters**: [`scripts/sheets_logger.py`](../scripts/sheets_logger.py) · [`examples/sample_prospects.csv`](../examples/sample_prospects.csv) · [`scripts/build_presentation.py`](../scripts/build_presentation.py)

Finally, [`scripts/sheets_logger.py`](../scripts/sheets_logger.py) syncs the complete 17-column matrix (`Status` through `Apollo ID`) via `gsheets` CLI (`mutate create`, `import-csv`, `format --bg-color "#1A73E8"`, and `freeze --rows 1`) with automatic local CSV fallback and optional Google Slides PDF export.

![Stage 6 - Live-Call Google Sheet and Output Sync](screenshots/06_sheets_output_and_deck.png)

---

## Reproduce Locally (Zero-Credit Demo Mode)

```bash
# 1. Verify repository hygiene & zero hardcoded secrets
python scripts/verify_no_secrets.py

# 2. Inspect sample ICP, dossier, and 17-column matrix outputs
cat examples/sample_icp.md
cat examples/dossiers/sample_company_dossier.md

# 3. Sync sample matrix to Google Sheets (requires gsheets CLI auth)
python scripts/sheets_logger.py import "Demo Multi-Thread Matrix" examples/sample_prospects.csv
```
