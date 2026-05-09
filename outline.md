# Outline — Cybersec Skills 101

> 10 modules. Every module maps to ≥1 wiki page (Phase 5 quality gate).

The course follows a **framework arc**: understand the library → walk through each of the 5 frameworks individually → see them composed in cross-mapping → dissect a real skill → build your own → ship a capstone.

## Module map

| # | Module | Outcome | Wiki sources | Source raw chapters |
|---|---|---|---|---|
| 1 | **What is the cybersecurity skill library?** | Learner can describe the library in one sentence and name what makes it different from a tool catalog. | [`concept:cybersec-skill-library`](wiki/concept-cybersec-skill-library.md) · [`concept:agentskills-io-standard`](wiki/concept-agentskills-io-standard.md) · [`pattern:installing-skills`](wiki/pattern-installing-skills.md) | library-overview, attack-coverage |
| 2 | **MITRE ATT&CK** | Learner can name the 14 tactics and explain how the library covers ATT&CK. | [`framework:mitre-attack`](wiki/framework-mitre-attack.md) | mapping-mitre-attack, mapping-attack-coverage, attack-coverage |
| 3 | **NIST CSF 2.0** | Learner can name the 6 functions and read a CSF mapping in a skill's frontmatter. | [`framework:nist-csf-20`](wiki/framework-nist-csf-20.md) | mapping-nist-csf, mapping-nist-csf-alignment |
| 4 | **MITRE ATLAS** | Learner can explain why AI/ML systems need their own threat taxonomy. | [`framework:mitre-atlas`](wiki/framework-mitre-atlas.md) | library-overview (single-source caveat) |
| 5 | **MITRE D3FEND** | Learner can recognize a defensive countermeasure mapping vs an offensive one. | [`framework:mitre-d3fend`](wiki/framework-mitre-d3fend.md) | library-overview (single-source caveat) |
| 6 | **NIST AI RMF** | Learner can explain why AI risk management lives alongside cybersecurity frameworks. | [`framework:nist-ai-rmf`](wiki/framework-nist-ai-rmf.md) | library-overview (single-source caveat) |
| 7 | **Cross-framework mapping in practice** | Learner can take any skill and identify all framework hits. | [`concept:cross-mapping`](wiki/concept-cross-mapping.md) · [`pattern:cross-mapping-in-practice`](wiki/pattern-cross-mapping-in-practice.md) | mappings-overview, sample skills |
| 8 | **Walk through a real skill** | Learner can read any SKILL.md fluently — frontmatter, scripts, references. | [`pattern:skill-anatomy`](wiki/pattern-skill-anatomy.md) · 4 sample skill pages | 7 sample SKILL.md raw files |
| 9 | **Build your own security skill** | Learner can author a SKILL.md spec from scratch and validate it. | [`pattern:skill-anatomy`](wiki/pattern-skill-anatomy.md) · [`pattern:installing-skills`](wiki/pattern-installing-skills.md) · [`concept:agentskills-io-standard`](wiki/concept-agentskills-io-standard.md) | library-overview, all sample skills |
| 10 | **Capstone — ship one skill mapped to all 5 frameworks** | Learner ships one custom security skill: spec + scripts/ + references/ + frontmatter mappings to all 5 frameworks. | _(synthesizes all 15 wiki pages)_ | (all sources) |

## Coverage check

| Wiki page | Cited in modules |
|---|---|
| concept:cybersec-skill-library | 1 |
| concept:agentskills-io-standard | 1, 9 |
| concept:cross-mapping | 7 |
| framework:mitre-attack | 2 |
| framework:nist-csf-20 | 3 |
| framework:mitre-atlas | 4 |
| framework:mitre-d3fend | 5 |
| framework:nist-ai-rmf | 6 |
| pattern:skill-anatomy | 8, 9 |
| pattern:installing-skills | 1, 9 |
| pattern:cross-mapping-in-practice | 7 |
| skill:acquire-disk-image | 8 |
| skill:threat-actor-ttps | 8 |
| skill:ir-playbook | 8 |
| skill:cloud-siem | 8 |

✅ Every wiki page is cited by ≥1 module.

## Pacing

For a part-time learner (1-2 hours/session):

| Sprint | Modules | Sessions |
|---|---|---|
| Foundation | 1 | 1 |
| Frameworks tour | 2, 3, 4, 5, 6 | 5 |
| Composition + walkthrough | 7, 8 | 2-3 |
| Build | 9 | 2 |
| Capstone | 10 | 2-3 |

**Total: 12-14 sessions** ≈ 12-18 learner hours, matching the scope target.

## Module structure (template)

Each module page in `course-en.html` follows:

1. **Why this module** — 1-paragraph hook
2. **Prerequisites** — modules and tools assumed
3. **Concepts** — core ideas with wiki links
4. **Hands-on exercise** — concrete steps the learner runs
5. **Check yourself** — 3 questions
6. **Going further** — links to wiki and raw

## Done when (Phase 5 quality gate)

- [x] 10 modules defined with clear outcomes
- [x] Every module maps to ≥1 wiki page
- [x] Every wiki page cited by ≥1 module
- [x] Pacing maps to scope target (~12-18h)
- Next: Phase 6 — write `course-en.html` module bodies
