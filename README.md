# David Matzek

Senior Data & Systems Architect, Munich (hybrid) — open to permanent senior roles.

**AI automation for data-model governance.** With BMW since 2010: 9 years in
engineering, 5 of them in data architecture. I own BMW's VSS vehicle-data model
(180+ consuming applications) and built a 7-agent AI system that replaced two
consultants and one internal position (~2.5 FTE) for governance, CI/CD and
release work — while weekly releases continued.

- Live site (EN/DE): [davidmatzek.github.io/DavidMatzek](https://davidmatzek.github.io/DavidMatzek/)
- CV (2 pages, PDF): [English](https://davidmatzek.github.io/DavidMatzek/assets/David-Matzek-CV.pdf) · [Deutsch](https://davidmatzek.github.io/DavidMatzek/assets/David-Matzek-Lebenslauf.pdf)
- [LinkedIn](https://www.linkedin.com/in/david-matzek-04114a10a) · [GitHub](https://github.com/DavidMatzek) · [david.matzek@proton.me](mailto:david.matzek@proton.me)

## Profile Overview

Where I help: keeping business-critical data operations running through budget
and headcount cuts, without losing long-term architecture quality.

What's next: AI is accelerating, and I want to build AI-driven data systems in
growing markets.

- Replace recurring manual work — and the consultant spend behind it — with AI automation.
- Give leadership data-backed transparency into status, cost, and risk.
- Keep platforms future-ready through governed evolution and release discipline.

## Proof in Numbers

- **~€350k/year** of governance cost avoided (~2.5 FTE: two consultants and one internal position replaced) by a 7-agent AI system.
- **~24 h → 35 min** estimated daily effort for a 240-consumer data model (3 people × 8 h), sustained after the January 2026 budget and consultant cut.
- **20 workdays** to deliver a self-service capability that had been open for 6 years, freeing budget for other constrained projects.
- **180+ apps** served at a sustained weekly release cadence with far less manual overhead.

## Featured Case: AI-Agent Automation for VSS Data-Model Governance

BMW's VSS (Vehicle Signal Specification) repo is the data model behind the
Vehicle Shadow stream, consumed by 180+ backend applications. Manual
pull-request (PR) review, board triage, release orchestration and CI-fixing
consumed ~2.5 FTE — two external consultants and one internal position — until
the budget for that setup was cut in January 2026. Non-technical stakeholders
couldn't contribute without engineering support.

What I built:

- **7 purpose-built AI agents** orchestrating ~15 reusable skills: auto-triage CI failures, auto-rebase conflicts, classify EU Data Act requirements, generate changelogs and version bumps, sort the release board.
- **"VSS Explorer" self-service UI** — contributors without repo access submit signal requests directly; a backend pipeline turns them into structured issues and auto-generates compliant PRs.
- **Cost-aware LLM tooling** — a linter + rewriter benchmarked across 3 model tiers to pick the most cost-efficient option at equal quality.

Impact:

- Avoided ~€350k/year (~2.5 FTE) of governance cost and ended the external consultant dependency, while serving 45+ regular contributors.
- Sustained a weekly release cadence through the budget cut, redirecting freed budget to other constrained projects.
- Delivered in parallel with a strategic `.vspec` → GraphQL (S2DM) data-model migration for the same 180+ applications.
- Work closely with COVESA: BMW's COVESA liaison department (set up for compliance reasons) works under my guidance, and I give implementation feedback to the VSS community.

Why this isn't on my public GitHub: almost all of this delivery runs inside
BMW's private GitHub Enterprise, so code and commit history can't be shared
publicly. I'm glad to walk through the architecture, agents, and results on
request.

More detail: [minicases.md](minicases.md)

## Experience

| Period | Role (BMW Group) | Focus |
| --- | --- | --- |
| 01/2025 — today | Data Steward & Data Model Owner | VSS data model (Vehicle Shadow), 180+ consumer apps; 7 AI agents + VSS Explorer; weekly releases; `.vspec` → GraphQL (S2DM) migration |
| 01/2023 — 12/2024 | Lead Data Designer | Early-phase data design across a 60+ ECU board net; E/E (physical bus) requirements |
| 11/2021 — 12/2022 | E/E Data Architect | Middleware-based (ADAPT) standardization; variant management and test automation |
| 04/2017 — 11/2021 | Specialist Function Development | Function owner, idea to go-live; ~€3M program over 3 years; 6 functions released to series |

Patent filings (inventor): WO2020083962A1 (sole, granted in the US as
US11891849B2), WO2020011655A1 (sole), DE102018209967A1 (co-inventor).

More detail: [experience.md](experience.md) · [patents-publications.md](patents-publications.md)

## Education

- M.Sc. Systems Engineering, University of Applied Sciences Munich (10/2018 — 10/2021), in parallel to my full-time role at BMW.
- B.Eng. Mechatronics, University of Applied Sciences Esslingen (10/2013 — 01/2017), BMW SpeedUp scholarship.
- Exchange semester, Tecnológico de Monterrey, Mexico (08/2015 — 01/2016).
- Apprenticeship Mechatronics (IHK), BMW Group, Munich (09/2010 — 07/2013).

More detail: [education.md](education.md)

## Areas of Expertise

- **AI-agent automation of governance & delivery** — agent architectures and reusable skills that take over PR triage, CI-fixing, release orchestration and self-service contribution.
- **Data standardization across heterogeneous systems** — a shared semantic model and governance path that enables reuse instead of rework.
- **Stable interfaces for software-defined platforms** — abstraction layers and interface rules that protect delivery teams from low-level volatility.
- **Governing long-term architecture in regulated domains** — guardrails for quality, testability and maintainability without slowing teams down.

More detail: [architecture.md](architecture.md) · [competencies.md](competencies.md)

## Skills & Tools

- **AI & Automation:** multi-agent architecture, reusable AI skills, GitHub Copilot, MCP integration, self-service pipelines, LLM cost/performance benchmarking.
- **Architecture & Data:** data architecture, governance & ownership, domain modeling & ontologies, interface design, semantic consistency.
- **Methods & Engineering:** MBSE, CI/CD & automated testing, trunk-based development, semantic versioning, weekly release management.
- **Tools:** Git & GitHub, Python, YAML, GraphQL SDL, Cloud, VS Code, COVESA VSS, JIRA & Confluence, ALM Octane.

More detail: [skills-tools.md](skills-tools.md)

## Key Terms

- **COVESA** — Connected Vehicle Systems Alliance; the open industry body that maintains the VSS standard.
- **VSS** — Vehicle Signal Specification; COVESA's open standard for modeling vehicle data in one shared vocabulary.
- **S2DM** — Simplified Semantic Data Modeling; a graph/GraphQL-based way to express the VSS data model.
- **FTE** — Full-Time Equivalent; one person's full-time workload.
- **MBSE** — Model-Based Systems Engineering.
- **E/E · ECU** — Electrical/Electronic architecture of a vehicle; Electronic Control Unit.
- **MCP** — Model Context Protocol; an open standard that lets AI agents use external tools and data.
- **EU Data Act** — EU regulation governing access to and sharing of connected-product data.

## For Recruiters and Hiring Teams

If you share a target role, I can provide a role-specific CV version aligned to
your requirements.

Repository assets for tailored CV creation:

- [profile/master/profile.yaml](profile/master/profile.yaml)
- [profile/evidence/highlights.md](profile/evidence/highlights.md)
- [cv/templates/cv-tailoring-template.md](cv/templates/cv-tailoring-template.md)

## How the Site and CV Are Built

The landing page (EN/DE) and the 2-page CV are generated from one content
source: `content/data.yaml` (facts) and `content/en.yaml` / `content/de.yaml`
(text). Edit those files, not the generated HTML or TeX. Build with
`./tools/build.ps1`; see [cv/README.md](cv/README.md).

## Contact

Munich, Germany (hybrid; I live in Nördlingen).

- Email: [david.matzek@proton.me](mailto:david.matzek@proton.me)
- LinkedIn: [linkedin.com/in/david-matzek-04114a10a](https://www.linkedin.com/in/david-matzek-04114a10a)
- GitHub: [github.com/DavidMatzek](https://github.com/DavidMatzek)

Side project: automated tendering software for German trades and construction
firms.
