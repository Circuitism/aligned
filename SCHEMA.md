# Entry Schema

Entries are YAML files. Keep them factual, concise, and reviewable. Required fields are marked below.

## Common fields

| Field | Required | Purpose |
| --- | --- | --- |
| `name` | yes | Public name of the project or organization |
| `url` | yes | Canonical public URL |
| `type` | yes | `software`, `protocol`, `platform`, `institution`, `network`, `fund`, `implementation`, or `research` |
| `status` | yes | `seed`, `active`, `proven-in-context`, `stalled`, `archived`, or `watchlist` |
| `summary` | yes | One or two factual sentences about what it does |
| `allocation_layers` | yes | One or more of `rights_floors`, `commons_reciprocity`, `democratic_missions`, `bounded_markets`, `machine_coordination` |
| `alignment_dimensions` | yes | Rubric notes for governance, ownership, ecological effect, capture resistance, evidence, and transferability |
| `evidence` | yes | Links or descriptions of operational use, independent evaluation, governance documents, source code, or documented outcomes |
| `limitations` | yes | Known weaknesses, capture risks, scope boundaries, or missing evidence |
| `last_reviewed` | yes | ISO date of the contributor's review |

## Project-specific fields

| Field | Required | Purpose |
| --- | --- | --- |
| `license` | recommended | Software, content, or data license |
| `maintainers` | recommended | Accountable maintainers or steward organization |
| `interoperability` | optional | APIs, standards, federation, data portability, or protocol compatibility |

## Organization-specific fields

| Field | Required | Purpose |
| --- | --- | --- |
| `legal_form` | recommended | Cooperative, nonprofit, public institution, network, fund, company, or hybrid |
| `governance_url` | recommended | Public governance, bylaws, annual report, or accountability documentation |
| `funding_model` | recommended | Membership, grants, earned revenue, public funding, investment, donations, or mixed |

## Evidence quality

Use specific evidence where possible:

- production deployment or active public use;
- independent evaluation or peer-reviewed research;
- audited financial or governance records;
- public bylaws, charters, licensing, and decision processes;
- incident reports and failure analyses;
- reproducible technical documentation.

Launch announcements, token prices, social-media follower counts, and founder interviews are weak evidence. They may be included only as context, never as proof.

## Review standard

An entry can be accepted without being perfect. It cannot be accepted if its central claims are unverifiable or if it hides major control, financing, privacy, security, or ecological risks.
