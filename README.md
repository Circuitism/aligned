# Circuitism Aligned Projects

A public catalog of projects, organizations, protocols, and institutions whose work is materially aligned with the Circuitist allocation stack:

1. **Rights floors** — universal access to the material and institutional prerequisites of freedom.
2. **Commons reciprocity** — shared stewardship of resources, knowledge, infrastructure, and ecological systems.
3. **Democratic missions** — accountable collective investment in public priorities.
4. **Bounded markets** — exchange where useful, constrained by rights, ecology, anti-monopoly rules, and democratic legitimacy.
5. **Machine coordination** — programmable resource allocation under democratic control, privacy, security, auditability, and human override.

This repository is not a hall of fame and not an endorsement machine. It is a **living evidence map**. Entries should help people find credible collaborators, learn from real implementations, identify reusable infrastructure, and expose gaps where new projects are needed.

## What belongs here

A project may be listed if it does at least one of the following:

- expands or operationalizes universal rights floors;
- builds commons governance, cooperative ownership, steward ownership, or democratic enterprise;
- develops participatory, deliberative, or otherwise accountable governance capacity;
- reduces monopoly, rent extraction, surveillance, dependency, or infrastructural capture;
- creates open protocols or public-interest infrastructure for coordination;
- supports ecological regeneration within scientifically plausible limits;
- helps machine coordination serve public priorities rather than enclosure;
- documents failure modes so others can avoid repeating them.

Projects do not need to use the word “Circuitism.” Many will predate it or disagree with parts of it. Alignment means structural contribution, not ideological purity.

## What does not belong

Do not submit projects whose primary model depends on:

- speculative token extraction without credible public utility;
- surveillance, behavioral manipulation, or non-consensual data extraction;
- unaccountable governance hidden behind decentralization rhetoric;
- ecological claims without measurement or plausible system boundaries;
- “community ownership” branding without enforceable stakeholder rights;
- hate, harassment, coercion, or authoritarian capture;
- anonymous control of critical infrastructure by unaccountable insiders.

Open-source licensing alone is not enough. A nominally open project can still be captured, extractive, or unsafe. Conversely, a proprietary project may sometimes be included if it demonstrates a valuable institutional mechanism—but the entry must explain that limitation clearly.

## Repository structure

```text
projects/          concrete software, protocol, platform, or implementation projects
organizations/     organizations, institutions, networks, funds, and advocacy bodies
templates/         YAML templates used for new entries
.github/           pull-request and issue guidance
PRINCIPLES.md      alignment principles and evaluation rubric
SCHEMA.md          entry schema and review rules
CONTRIBUTING.md    contribution workflow and evidence requirements
USE_CASES.md       candidate applications, protocols, and repository roadmap
```

## Add a project or organization

The intended contribution path is a pull request.

1. **Fork this repository.**
2. Copy the appropriate template:
   - `templates/project.yaml` for a project, protocol, tool, or implementation;
   - `templates/organization.yaml` for an organization, institution, fund, or network.
3. Create a new kebab-case YAML file in `projects/` or `organizations/`.
4. Fill every required field honestly, including `limitations` and `evidence`.
5. Do not claim “proof” where there is only a whitepaper, launch announcement, or aspiration.
6. Open a pull request using the project-entry template.
7. Answer review questions about governance, ownership, funding, capture risks, ecological claims, and real-world use.

A minimal pull request should make exactly one entry change. Larger batch submissions are welcome only when the entries are closely related and each still has complete evidence.

## Entry statuses

Entries use one of the following statuses:

- `seed` — promising but thinly evidenced or early-stage;
- `active` — currently operating and publicly documented;
- `proven-in-context` — credible evidence of working use in a bounded context;
- `stalled` — unmaintained, inactive, or unclear operational status;
- `archived` — no longer active but historically or technically instructive;
- `watchlist` — potentially important, but capture, legitimacy, safety, or claims require monitoring.

Status is not a moral ranking. A failed or stalled project can be extremely valuable if its failure mode is documented.

## Alignment dimensions

Reviewers evaluate entries across eight dimensions:

| Dimension | Core question |
| --- | --- |
| Rights impact | Does it strengthen or weaken universal material and civic standing? |
| Ownership and control | Who owns the asset, platform, data, infrastructure, or surplus? |
| Governance | Who can decide, contest, appeal, audit, or exit? |
| Allocation mechanism | Which layer of the Circuitist stack does it serve? |
| Ecological effect | Does it respect real throughput, land, energy, and system boundaries? |
| Capture resistance | Can insiders, investors, states, platforms, or charismatic leaders capture it? |
| Evidence quality | Is there credible evidence of use, effect, or failure? |
| Transferability | Can others reuse the mechanism without copying the entire context? |

See `PRINCIPLES.md` for the full rubric.

## Important cautions

- Inclusion is **not endorsement**.
- Alignment is **contextual**, not binary.
- Projects can be useful in one layer and harmful in another.
- Decentralization, openness, participation, and innovation are not intrinsically virtuous.
- Every entry should state limitations. An entry without limitations is usually marketing.

## Initial scope

The first catalog entries are illustrative, not exhaustive. They are included to show the desired level of specificity and the difference between a software project, an institutional network, and an implementation-support organization.

## License

Unless otherwise noted, catalog text and metadata are dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). Trademarks, names, and logos belong to their respective owners.
