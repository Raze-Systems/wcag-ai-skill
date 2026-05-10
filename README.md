# WCAG 2.2 AI Skill

This repository contains an AI agent skill for working with the [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/).

The skill turns WCAG 2.2 into practical guidance for web design, frontend implementation, content review, accessibility QA, remediation planning, and conformance documentation.

## What It Does

Use this skill to help produce:

- Accessibility requirements for pages, flows, components, and design systems.
- WCAG 2.2 design and implementation guidance.
- Audit findings with user impact, criteria, severity, remediation, and acceptance tests.
- QA checklists for keyboard, focus, screen reader, contrast, zoom, media, forms, authentication, and dynamic interfaces.
- Conformance planning for Level A, AA, or AAA.

## What It Does Not Do

This skill does not provide legal certification, medical advice, automated conformance guarantees, overlays, or pre-built component libraries.

Automated tools can support review, but WCAG conformance still requires manual inspection, assistive technology checks, and complete process testing.

## Project Structure

```text
.agents/skills/wcag-2.2/
├── SKILL.md
├── agents/openai.yaml
└── references/
```

- `SKILL.md` defines the skill behavior, boundaries, response protocol, and WCAG 2.2 surface map.
- `agents/openai.yaml` contains display metadata and the default prompt.
- `references/` contains focused guidance for each WCAG area, including text alternatives, media, structure, contrast, keyboard access, focus, input modalities, forms, authentication, ARIA, SPAs, design systems, privacy, security, and evaluation reporting.

## Usage

Reference the skill in an agent session when reviewing or planning accessible web work:

```text
Use $wcag-2.2 to evaluate the accessibility of this web content.
```

Good requests include:

- "Review this checkout flow against WCAG 2.2 AA."
- "Create accessibility acceptance criteria for this modal."
- "Identify keyboard and focus requirements for this dashboard."
- "Draft a WCAG 2.2 remediation plan from these audit notes."
- "Define design-system accessibility requirements for buttons and form fields."

## Standards Basis

The normative source is the W3C WCAG 2.2 Recommendation. The skill treats WCAG as the baseline, not the ceiling, and emphasizes perceivable, operable, understandable, and robust web experiences.

WCAG 2.2 has 86 active success criteria. Level AA includes all Level A and AA criteria; Level AAA includes A, AA, and AAA. WCAG 2.2 removed 4.1.1 Parsing as an active success criterion, though valid markup remains a useful quality practice.

## License

AGPL-3.0
