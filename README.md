# Autonomous B2B Prospecting Swarm: Account-First & Multi-Thread Engine

[![CI & Secret Verification](https://github.com/chandanonquest/multithread-prospector/actions/workflows/ci.yml/badge.svg)](https://github.com/chandanonquest/multithread-prospector/actions/workflows/ci.yml)
[![Python Version](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-blue)](https://www.python.org/)
[![Security: Pre-flight Validated](https://img.shields.io/badge/secrets-pre--flight%20scanned-success)](scripts/verify_no_secrets.py)

An account-centric B2B prospecting engine that prioritizes **Company Suitability First** before looking for individuals. It analyzes target accounts, calculates fit scores, builds comprehensive company intelligence dossiers, maps a 3-tier stakeholder ladder (Managers -> Directors -> VPs/CXOs), crafts role-specific soundbites anchored in the company's macro scenario, and synchronizes everything to an intuitive, live-call-ready Google Sheet.

```mermaid
flowchart TD
    A["1. Product & Value Architecture"] --> B["2. Company Discovery & Suitability Scoring"]
    B --> C{"3. Account Qualification Gate"}
    C -->|Fit Confirmed| D["4. Deep Company Dossier Generation"]
    C -->|Unfit / Reject| B
    D --> E["5. Multi-Thread Stakeholder Ladder (Mgrs -> Dirs -> VPs)"]
    E --> F["6. Role-Specific Hooks, Soundbites & Cheat Sheets"]
    F --> G["7. Intuitive Live-Call Google Sheet & CSV Sync"]
```

---

## Why Account-First & Multi-Threading?

1. **Company Suitability First**: Finding people at companies that don't need your product wastes outreach capacity. We qualify the company's growth, tech stack, and pain points before searching for people.
2. **Company Intelligence Dossiers**: Rather than fragmented notes on isolated individuals, every target company gets a centralized dossier (`dossiers/dossier_<company_slug>.md`) capturing macro scenario, expansion triggers, identified tech stack, and objection cheat sheets.
3. **Multi-Thread Stakeholder Ladder**: Takes multiple strategic shots at an account across 3 levels:
   - **Tier 1 (Managers / Lead ICs)**: Warm-up inquiry, operational ground truth, day-to-day friction discovery.
   - **Tier 2 (Directors / Heads of Function)**: Operational leverage, developer velocity, building the internal business case.
   - **Tier 3 (VPs / CXOs / Economic Buyers)**: Gross margin protection, risk reduction, strategic executive ROI.
4. **Intuitive Live-Call Google Sheet**: A standardized 17-column layout displaying the company's scenario, tech stack, and economic wedge alongside individual role hooks, soundbites, and next-step asks—designed for instant reference during live conversations.

---

## Visual Workflow Walkthrough

Follow the complete end-to-end journey—from **ICP generation** and **preference calibration** through **3-tier multi-thread orchestration** and **17-column Google Sheets sync**—in the [Full Stage-by-Stage Walkthrough](docs/WALKTHROUGH.md).

| Stage | Highlights | Preview |
| :--- | :--- | :---: |
| **1. ICP Generation** | Extracts value wedge & 6-dimension boundaries into Apollo search filters (`sample_icp.json`). | ![Stage 1 - ICP Generation](docs/screenshots/01_icp_generation.png) |
| **2. Preferences & Security Gate** | Calibrates verticals/tiers, runs `verify_no_secrets.py`, and enforces masked API key confirmation. | ![Stage 2 - Preferences & Gate](docs/screenshots/02_preference_selection_gate.png) |
| **5. Multi-Thread Swarm** | Fans out parallel workers across Managers -> Directors -> VPs with role-anchored hooks. | ![Stage 5 - Multi-Thread Ladder](docs/screenshots/05_multithread_swarm_ladder.png) |
| **6. Live-Call Output** | Syncs a styled, frozen-header 17-column Google Sheet (`sheets_logger.py`), CSV fallback & Slides PDF. | ![Stage 6 - Google Sheets Output](docs/screenshots/06_sheets_output_and_deck.png) |

> See all 6 annotated stages (including Company Suitability Scoring and Deep Dossier Generation) in [docs/WALKTHROUGH.md](docs/WALKTHROUGH.md).

---

## Repository Structure

```text
├── .agents/
│   ├── plugins/apollo/          # Apollo MCP plugin configurations
│   ├── rules/AGENTS.md          # Workspace operating rules
│   └── skills/                  # Autonomous prospecting swarm skill
├── .github/
│   ├── ISSUE_TEMPLATE/          # Structured YAML issue forms & contact links
│   ├── workflows/ci.yml         # CI pipeline with secret scanner & syntax tests
│   ├── dependabot.yml           # Automated monthly dependency updater
│   └── PULL_REQUEST_TEMPLATE.md # Standard PR checklist and quality gates
├── config/
│   └── credentials.example.json # Safe template for local credentials
├── docs/
│   ├── screenshots/             # Annotated workflow stage screenshots
│   └── WALKTHROUGH.md           # End-to-end visual workflow walkthrough
├── examples/
│   ├── dossiers/                # Example target company intelligence dossiers
│   ├── sample_icp.json          # Example ICP & offering configuration
│   ├── sample_icp.md            # Formatted ICP sample document
│   └── sample_prospects.csv     # 17-column sample multi-thread dataset
├── scripts/
│   ├── apollo_client.py         # REST interface with organization & stakeholder search
│   ├── build_presentation.py    # Generates slide summaries
│   ├── generate_batch_leads.py  # Sample batch processor
│   ├── prospecting_workflow.py  # Core account-first prospecting engine
│   ├── setup_env.py             # Local environment initialization utility
│   ├── sheets_logger.py         # 17-column Google Sheets formatter and CSV sync
│   └── verify_no_secrets.py     # Pre-commit secret scanner
├── templates/
│   ├── account_fit_framework.md # Company suitability and scoring framework
│   ├── company_dossier_template.md # Company intelligence dossier blueprint
│   ├── icp_framework.md         # 6-dimension ICP definition guide
│   ├── multi_thread_matrix.md   # 3-tier stakeholder ladder guide
│   └── outreach_framework.md    # Structure for hooks, soundbites, and drafts
├── .env.example                 # Environment variables template
├── .gitattributes               # Cross-platform LF line endings normalization
├── .gitignore                   # Exclusions for keys, client dossiers, and lead data
├── .pre-commit-config.yaml      # Pre-commit hygiene and secret validation
├── AGENTS.md                    # Agent & contributor operating rules
├── CONTRIBUTING.md              # Development and contribution guide
├── SECURITY.md                  # Security and disclosure policy
└── requirements.txt             # Python dependencies
```

---

## Quickstart & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/chandanonquest/multithread-prospector.git
cd multithread-prospector
```

### 2. Configure Local Credentials Safely

```bash
python scripts/setup_env.py --key YOUR_APOLLO_API_KEY
```

> **Security Guarantee**: `.env`, `config/credentials.json`, client dossiers, and output lead datasets are strictly ignored by `.gitignore`. They will never be tracked or committed to GitHub.

### 3. Verify No Secrets

```bash
python scripts/verify_no_secrets.py
```

---

## Running the Pipeline

### Option A: Analyze an Account via Domain

Run account suitability analysis, generate a company dossier, and map the multi-thread ladder:

```bash
python scripts/prospecting_workflow.py --domain "cloudflow.io" --output-csv "output_cloudflow.csv" --skip-sheets
```

To sync directly to Google Sheets:

```bash
python scripts/prospecting_workflow.py --domain "cloudflow.io"
```

### Option B: Via Antigravity Agent Swarm

When operating within an Antigravity agent session:
1. Provide the target company domain or target vertical.
2. The agent qualifies the company, calculates the fit score, and generates the company dossier.
3. Review and approve the account to automatically discover the multi-tier stakeholder ladder and sync to Google Sheets.

---

## Contributing

See our [Contribution Guidelines](CONTRIBUTING.md) and [Security Policy](SECURITY.md) before submitting pull requests.

1. Fork this repository and create a feature branch (`git checkout -b feat/your-feature`).
2. Ensure `python scripts/verify_no_secrets.py` passes with zero warnings.
3. Submit a pull request.
