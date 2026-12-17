# Claude Skills Library for Sustainability Professionals

An open-source library of **SKILL.md files** for sustainability practitioners working with [Claude](https://claude.ai) and [Claude Code](https://claude.ai/claude-code).

Skills are reusable instruction files that teach Claude a specific workflow once, so you stop re-writing context in every session. This library focuses on skills purpose-built for sustainability work: emissions accounting, disclosure reporting, supply chain analysis, stakeholder communication, and more.

> **Have a skill to share?** [Submit it here](https://github.com/ppwa-io/sustainability-skills-library/issues/new?template=submit-skill.yml) using a simple form. No Git experience needed.

---

## What is a SKILL.md?

A SKILL.md file is a structured prompt template that tells Claude exactly how to handle a specific, repeatable task. Instead of writing the same context into every conversation, you drop a skill into Claude Code or reference it in your prompt, and Claude executes the workflow correctly every time.

Skills are especially powerful for sustainability work because:

- Regulatory frameworks (GHG Protocol, CSRD, TCFD) require precise, consistent methodology
- Disclosure workflows involve the same document structures repeatedly
- Many practitioners are not developers, skills make AI workflows accessible without code

---

## Skill Categories

| Category | What's covered |
|---|---|
| **Emissions and climate** | Scope 1/2/3 calculations, spend-based EEIO (Environmentally-Extended Input-Output) methodology, emission factor lookups, climate risk, and identifying where decarbonisation creates operational cost advantage |
| **Reporting and disclosure** | GRI (Global Reporting Initiative), CSRD (Corporate Sustainability Reporting Directive)/ESRS, TCFD (Task Force on Climate-related Financial Disclosures), ISSB (International Sustainability Standards Board)/IFRS S1-S2 gap analysis and drafting, ESG (Environmental, Social, and Governance) data quality checks, and translating disclosure data into board-level strategic narratives |
| **Supply chain and procurement** | Supplier data collection, Scope 3 Category 1 workflows, supplier assessment, and building supply chain resilience intelligence beyond compliance screening |
| **Regenerative agriculture** | Regenerative sourcing assessment, field inspection preparation, research synthesis, and return-on-investment modeling for regenerative practices |
| **Research and writing** | Regulatory monitoring, competitive landscape, literature synthesis, emerging risk scanning, and drafting proposals, scope-of-work documents, and evidence briefs |
| **Strategy and business case** | Materiality assessment, target-setting frameworks, transition planning, business cases, and designing business systems where sustainability and resilience are built in by default |
| **Communications and visuals** | Board briefs, investor narratives, ESG summary documents, data visualization, and article graphics |
| **Other** | Anything that does not fit above. Suggest a new category when you submit |

---

## Using a Skill

Each skill is a self-contained folder with a `SKILL.md` file and any supporting assets.

**In Claude Code** (recommended for repeatable workflows):
```bash
# Project-scoped
cp -r <skill-folder> <your-project>/.claude/skills/

# User-scoped (available across all your projects)
cp -r <skill-folder> ~/.claude/skills/
```

**In Claude.ai** (for one-off use):
Copy the contents of `SKILL.md` into your conversation as context, then describe your task.

Each skill's own README includes any setup steps, required inputs, and example outputs.

---

## Contributing a Skill

Contributions are welcome. There are two ways to submit a skill:

**Option 1: Use the submission form (easiest).** [Fill out the form](https://github.com/ppwa-io/sustainability-skills-library/issues/new?template=submit-skill.yml) with your skill name and paste in the skill or a link to it. Every other field is optional, and we will help format it into the library.

**Option 2: Open a pull request.**

1. Fork this repository
2. Create a folder named after your skill (e.g., `scope3-category1-spend-based/`)
3. Include:
   - `SKILL.md`, the skill file itself, following the template below
   - `README.md`, a brief description, use case, example inputs/outputs, and any dependencies
4. Open a pull request with a short description of the workflow your skill covers

**Skill file template:**
```
---
name: your-skill-name
description: >
  One-sentence description of what this skill does and when to use it.
  Include trigger phrases, the kinds of requests that should invoke it.
category: [Emissions and climate | Reporting and disclosure | Supply chain and procurement | Regenerative agriculture | Research and writing | Strategy and business case | Communications and visuals | Other]
framework_alignment: [GHG Protocol | GRI | CSRD | TCFD | TNFD | ISSB | SBTi | EU Taxonomy | General]
audience_level: [Beginner | Intermediate | Advanced]
claude_interface: [Claude.ai | Claude Code | API]
---

# Skill Title

[Skill instructions here]
```

---

## Guidelines for Contributors

- **Keep skills methodology-neutral** where possible, skills that follow published frameworks (GHG Protocol, GRI Standards) are more broadly useful than organization-specific workflows
- **Do not include proprietary data**, client-specific content, or confidential organizational information
- **Tested skills only**, please verify your skill produces correct output before submitting
- **Cite your sources**, if a skill implements a specific methodology, link to the source document in the README

---

## Skills Index

| Skill | Category | Framework | Level |
|---|---|---|---|
| AI × Sustainability Weekly Scan | Research and writing | General | Beginner |
| Field Inspection Prep | Regenerative agriculture | General | Intermediate |
| Low-Compute Article Visuals | Communications and visuals | General | Advanced |
| RegenAg Research Synthesis | Regenerative agriculture | General | Intermediate |
| RegenAg ROI (Return on Investment) Model | Regenerative agriculture | GHG Protocol \| SBTi \| General | Intermediate |
| RegenAg Supplier Assessment | Regenerative agriculture | GHG Protocol \| GRI \| General | Intermediate |
| Research Writing Assistant | Research and writing | General | Advanced |
| *(more skills coming, [submit yours](https://github.com/ppwa-io/sustainability-skills-library/issues/new?template=submit-skill.yml)!)* | | | |

---

## About This Library

This library was initiated by [PPWA](https://ppwa.io), a sustainable innovation studio with a goal to support sustainability professionals to use AI effectively without requiring a technical background.

If you have a sustainability workflow you'd like to see as a skill, [submit it through the form](https://github.com/ppwa-io/sustainability-skills-library/issues/new?template=submit-skill.yml) or [open an issue](../../issues/new) describing the use case.

---

## License

MIT. Use, modify, and republish freely. Attribution appreciated but not required.
