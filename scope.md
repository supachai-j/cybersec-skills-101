# Scope — Cybersec Skills 101

## Outcome (one sentence)

**Learners can read across all 5 cybersecurity frameworks and use cross-mappings to leverage the [Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) library with their AI agents.**

By the end of the course, a learner can: explain what each framework covers, recognize cross-framework patterns in a single skill, install the skill library on a Claude Code / Copilot / Cursor / Gemini CLI agent, walk through a real skill end-to-end, and design + ship their own framework-mapped security skill.

## Audience

**Broad — security analysts, AI engineers, and developers entering AI-security overlap.**

| Persona | What they bring | What they want |
|---|---|---|
| Security analyst (SOC, IR, threat hunter) | deep security domain | how to use AI agents on real investigations |
| AI engineer building security agents | LLM/Claude fluency | which skills to load, how to structure |
| DevSecOps / platform engineer | cloud + automation | embedding the library in pipelines |
| Curious developer | shell + git | understanding the AI-security overlap |

The course assumes shell + git fluency. Deep security expertise is **not** required — the course teaches the framework vocabulary alongside the AI-agent integration.

## Format

**Full self-paced course, multi-session, bilingual EN + TH.**

- Reading: `course-en.html` / `course-th.html` (~10 modules)
- Slides: `slides/training-en.html` / `training-th.html` (instructor-led / self-pace)
- Narrated audio: per-slide TTS via Gemini, with transcript drawer + live captions
- Hands-on exercises: install the library, query a skill, walk through a real skill, build one of your own
- Project: each learner ships **one custom security skill** mapped to all 5 frameworks

Estimated learner time: **~12-18 hours** across multiple sessions.

## Languages

Bilingual EN + TH, full mirror.

- EN-first authoring (per skill convention)
- TH mirror via `/translating-to-thai-technical` after EN content stabilises (slides, course, AND speaker notes)
- Source library is EN; Thai phrasings constructed naturally for the bilingual track

## Source corpus

Primary: [`mukul975/Anthropic-Cybersecurity-Skills`](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) — 754 skills · 26 domains · 5 framework mappings · 6.1k stars. Apache-2.0 community project.

Captured into `raw/`:
- `README.md` — overview, framework intros, quick-start
- `ATTACK_COVERAGE.md` — MITRE ATT&CK mapping doc
- `index.json` summary — skill catalog
- `mappings/` — 5 framework mapping files
- 5-10 representative skills (one per major domain) — for skill-anatomy modules

Secondary references (not captured, linked from wiki):
- [agentskills.io](https://agentskills.io) — open standard
- MITRE ATT&CK, NIST CSF 2.0, MITRE ATLAS, MITRE D3FEND, NIST AI RMF — official framework docs

## Course outline (10 modules)

1. **What is the cybersecurity skill library?** — 754 skills, 26 domains, 5 frameworks, agentskills.io standard
2. **MITRE ATT&CK** — 14 tactics, 200+ techniques, adversary TTPs
3. **NIST CSF 2.0** — 6 functions, 22 categories, organizational posture
4. **MITRE ATLAS** — 16 tactics, 84 techniques, AI/ML adversarial threats
5. **MITRE D3FEND** — 7 categories, 267 techniques, defensive countermeasures
6. **NIST AI RMF** — AI risk management framework
7. **Cross-framework mapping in practice** — one skill → five framework hits
8. **Walk through a real skill** — anatomy: frontmatter, scripts, references
9. **Build your own security skill** — spec + lifecycle
10. **Capstone — ship one skill mapped to all 5 frameworks** — hands-on

## Non-goals

- This is **not** a deep dive on every one of the 754 skills. The course teaches *how to use* the library; learners pick which skills to leverage.
- This is **not** a ground-up cybersecurity intro. We assume the learner has heard of phishing and SIEM. We do not teach networking fundamentals.
- This is **not** an LLM-fundamentals course. We assume the learner has used an AI agent before.

## Done when (Phase 1 quality gate)

- [x] `scope.md` committed with one-sentence outcome, audience, format, source corpus, outline
- Next: Phase 2 — capture primary sources into `raw/`
