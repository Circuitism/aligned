# Circuitist Use Cases and Candidate Repositories

This document maps possible applications and protocols that could translate Circuitist principles into operational infrastructure. These are design candidates, not commitments. Each requires pilot evidence, threat modeling, legal review, and a clear account of what it does **not** solve.

## Repository architecture

A healthy ecosystem should not begin as one monolithic application. It should separate:

1. **Protocols and schemas** — stable, reviewable definitions of claims, constraints, rights, provenance, allocation events, and accountability.
2. **Reference implementations** — software that demonstrates a protocol in a bounded context.
3. **Pilot deployments** — jurisdiction- and community-specific instances with explicit governance.
4. **Evidence repositories** — evaluation data, failure reports, implementation notes, and counterexamples.
5. **Legal and institutional templates** — bylaws, conversion documents, procurement language, fiduciary duties, and governance mechanisms.

Recommended organizational pattern:

```text
Circuitism/protocols                    shared schemas and protocol specifications
Circuitism/pilot-<name>                 bounded implementation pilots
Circuitism/<application>                reusable applications or reference implementations
Circuitism/<domain>-evidence            evaluation, case studies, failure reports
Circuitism/aligned                      this catalog
```

Do not create a token-first ecosystem. If programmable exchange or accounting is useful, it should be subordinate to rights, ecological constraints, democratic legitimacy, privacy, and contestability.

## Candidate repositories

### 1. `assembly-implementation-tracker`

**Type:** application and public-accountability protocol  
**Allocation layer:** democratic missions  
**Problem:** Citizens' assemblies, participatory budgeting, and participatory planning often produce recommendations that are selectively implemented, silently transformed, or ignored.

**Core use case:**

Track every proposal through a public lifecycle:

```text
proposed → acknowledged → accepted / modified / rejected → budgeted → implemented → evaluated
```

Each state transition should require an accountable actor, timestamp, public rationale, cost estimate, implementation deadline, and evidence link.

**MVP:**

- public proposal registry;
- implementation-status dashboard;
- response deadlines and overdue indicators;
- diff view showing how proposals were modified;
- participant notification and follow-up interface;
- exportable CSV/JSON evidence trail.

**Important safeguards:**

- Do not equate textual similarity with real implementation.
- Preserve minority statements and dissenting evidence.
- Avoid public exposure of participant personal data.
- Make administrative modification visible rather than pretending consensus.

**Why this is a strong first repo:** bounded scope, immediate civic utility, direct connection to existing evidence on cherry-picking, and no need to solve general post-money allocation.

---

### 2. `rights-floor-atlas`

**Type:** data atlas, policy registry, and service-navigation application  
**Allocation layer:** rights floors  
**Problem:** Rights floors are often discussed abstractly, while actual access is fragmented across programs, jurisdictions, eligibility rules, administrative burdens, and implementation gaps.

**Core use case:**

Map what people are actually entitled to in a jurisdiction:

- housing and shelter;
- healthcare and medication;
- food assistance;
- childcare, eldercare, disability care;
- transport;
- education;
- legal aid;
- communications and digital access;
- energy and water.

The atlas should distinguish legal entitlement, practical availability, waiting time, administrative burden, exclusion rules, and unmet need.

**MVP:**

- jurisdiction-level service registry;
- eligibility and access pathway metadata;
- administrative-burden field;
- coverage-gap dashboard;
- machine-readable entitlement schema;
- community correction workflow.

**Important safeguards:**

- Never turn entitlement data into behavioral scoring.
- Do not expose sensitive beneficiary information.
- Separate entitlement navigation from enforcement or immigration/surveillance systems.
- Include offline and human-assisted access paths.

**Why this is a strong first repo:** it makes rights floors concrete without requiring a comprehensive alternative economy.

---

### 3. `commons-maintenance-ledger`

**Type:** protocol and reference implementation  
**Allocation layer:** commons reciprocity  
**Problem:** Commons depend on maintenance labor that is often invisible, unevenly distributed, or captured by a small number of contributors.

**Core use case:**

Create a privacy-preserving ledger for maintenance contributions and recurring obligations in community infrastructure, digital commons, housing cooperatives, land stewardship, mutual-aid networks, or shared equipment systems.

The ledger should record:

- recurring responsibilities;
- completed maintenance work;
- unmet maintenance burdens;
- rotation and reciprocity obligations;
- care burdens and accessibility constraints;
- recognition without automatically converting care into wage or token claims.

**MVP:**

- small-group maintenance registry;
- rotation scheduler;
- contribution and burden dashboard;
- dispute/appeal workflow;
- exportable governance minutes.

**Important safeguards:**

- Recognition is not automatically compensation.
- Do not create a social-credit system.
- Do not expose care work or disability accommodations publicly.
- Avoid quantification theater: some contributions should remain qualitative.

**Why this is useful:** it addresses the free-rider and burnout problem without assuming money is the only reciprocity mechanism.

---

### 4. `open-logistics-mesh`

**Type:** coordination protocol and reference implementation  
**Allocation layer:** machine coordination plus commons reciprocity  
**Problem:** Surplus food, equipment, transport capacity, shelter space, care capacity, and emergency resources often exist but are not matched to need quickly or legitimately.

**Core use case:**

Define interoperable schemas for:

- available resources;
- verified need;
- time windows and perishability;
- transport and custody constraints;
- priority rules;
- rights constraints;
- allocation decisions and overrides;
- delivery confirmation;
- audit and failure reports.

The protocol should support human-governed matching for food redistribution, disaster response, mutual aid, community inventory, and local logistics.

**MVP:**

Start with one bounded domain, such as surplus food redistribution:

- donor inventory;
- recipient capacity;
- pickup windows;
- transport constraints;
- safety and chain-of-custody metadata;
- manual override;
- audit log.

**Important safeguards:**

- Do not treat algorithmic matching as inherently fair.
- Protect recipient privacy and location data.
- Model coercion risks in emergency systems.
- Make priority rules explicit and democratically revisable.
- Keep human override and appeal operational, not ceremonial.

**Why this is important:** it is a realistic stepping stone toward machine coordination without pretending that a universal post-money system already exists.

---

### 5. `ecological-constraint-registry`

**Type:** data protocol and public evidence registry  
**Allocation layer:** ecological constraints across the whole stack  
**Problem:** Ecological claims are often disconnected from physical system boundaries, while carbon and biodiversity accounting can be gamed through offsets, weak baselines, or narrow lifecycle boundaries.

**Core use case:**

Create a registry for ecological constraints and claims that distinguishes:

- absolute versus relative reduction;
- production versus consumption emissions;
- organizational versus lifecycle boundaries;
- direct operations versus supply chain;
- local improvement versus leakage;
- measured versus modeled outcomes;
- offset claims versus direct reduction;
- irreversible harm that cannot be offset.

**MVP:**

- machine-readable claim schema;
- evidence links and methodology metadata;
- uncertainty and system-boundary fields;
- public claim comparison interface;
- correction and challenge workflow.

**Important safeguards:**

- Do not create a greenwashing leaderboard.
- Do not collapse unlike harms into one score.
- Treat biodiversity, water, land, energy, materials, and toxicity as partially non-compensable.
- Require uncertainty and boundary disclosure.

**Why this matters:** it supports measurement discipline rather than ecological virtue signaling.

---

### 6. `steward-conversion-kit`

**Type:** legal/institutional template repository plus decision-support application  
**Allocation layer:** bounded markets and commons ownership  
**Problem:** Cooperatives, ESOPs, employee ownership trusts, community interest companies, and steward-ownership forms are often discussed as interchangeable when they distribute risk, surplus, control, liquidity, and exit rights very differently.

**Core use case:**

Help organizations compare conversion pathways using explicit institutional tests:

- who bears residual risk;
- who controls surplus;
- who can sell assets;
- what happens at dissolution;
- how members enter and exit;
- what investors can veto;
- how conversion debt is serviced;
- what happens in insolvency;
- what information rights members have;
- whether affected members democratically consent.

**MVP:**

- jurisdiction-specific template index;
- conversion decision matrix;
- governance-rights checklist;
- financing-structure comparison;
- red-flag scanner for shallow ownership;
- repository of anonymized conversion lessons.

**Important safeguards:**

- Do not provide jurisdiction-specific legal advice without qualified review.
- Do not treat ESOPs, cooperatives, trusts, and steward ownership as equivalent.
- Track debt and repurchase obligations explicitly.
- Include failure autopsies, not only success stories.

**Why this is high value:** it converts the manuscript's legal-form analysis into practical decision infrastructure.

---

### 7. `anti-capture-audit`

**Type:** governance evaluation protocol and auditing tool  
**Allocation layer:** cross-cutting constitutional constraint  
**Problem:** Projects often claim decentralization, participation, community ownership, or public benefit while concentrating control in founders, investors, infrastructure operators, or charismatic maintainers.

**Core use case:**

Create a structured audit of control surfaces:

- legal ownership;
- board and voting rights;
- admin keys and deployment credentials;
- treasury control;
- domain and hosting control;
- data access;
- code review and release authority;
- conflict-of-interest exposure;
- donor/investor conditions;
- succession and recall;
- emergency powers;
- appeal and audit access.

**MVP:**

- audit questionnaire;
- evidence attachment model;
- control-surface map;
- risk severity scoring;
- public summary and private sensitive-detail separation.

**Important safeguards:**

- Do not publish security-sensitive infrastructure details.
- Do not turn audit into a simplistic score.
- Include insider threats and state/corporate capture.
- Require re-audit after acquisitions, leadership transitions, or financing events.

**Why this matters:** anti-capture is central to Circuitism but usually remains rhetorical in aligned-project ecosystems.

---

### 8. `community-measurement-dashboard`

**Type:** dashboard application and measurement protocol  
**Allocation layer:** feedback across the whole stack  
**Problem:** Communities need feedback without reducing complex social and ecological health to GDP-like composite scores or dashboard theater.

**Core use case:**

Implement the manuscript's measurement distinction among:

- non-compensable constraints;
- plural domain dashboards;
- optional communication indices;
- uncertainty and missing-data visibility;
- distribution rather than averages;
- qualitative context and contestation.

**MVP:**

- domain dashboard for material security, power, ecology, legitimacy, resilience, and culture;
- threshold and non-compensable constraint layer;
- distribution view;
- missing-data and uncertainty display;
- public methodology editor with versioned changes.

**Important safeguards:**

- Do not produce one planetary or community score by default.
- Show distributional effects, not just averages.
- Protect privacy in small communities.
- Treat indicator selection as political and revisable.

## Recommended build order

### Phase 1: bounded civic infrastructure

1. `assembly-implementation-tracker`
2. `rights-floor-atlas`
3. `anti-capture-audit`

These are concrete, useful, low-token-risk, and directly connected to evidence already incorporated into the manuscript.

### Phase 2: commons and enterprise machinery

4. `commons-maintenance-ledger`
5. `steward-conversion-kit`
6. `community-measurement-dashboard`

These support institutional maintenance, conversion quality, and reflexive feedback.

### Phase 3: machine coordination experiments

7. `open-logistics-mesh`
8. `ecological-constraint-registry`

These should be built only after governance, privacy, audit, and failure-recovery requirements are explicit.

## Shared design requirements

Every candidate repo should begin with:

- a bounded use case;
- a named accountable steward;
- a threat model;
- a capture analysis;
- a privacy model;
- a data-minimization plan;
- an override and appeal mechanism;
- an evaluation plan;
- a failure-report template;
- explicit non-goals.

No repository should claim to implement “Circuitism” as a whole. Each should implement one mechanism inside a bounded institutional context and document where it fails.
