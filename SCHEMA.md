# SCHEMA — Cybersec Skills 101

> Constitution of this wiki. Every Ingest / Query / Lint operation reads this file.

## 1. Domain

Course on the [Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) library — 754 production-grade skills mapped to 5 frameworks (MITRE ATT&CK, NIST CSF 2.0, MITRE ATLAS, D3FEND, NIST AI RMF). Students learn the frameworks, the cross-mappings, and how to design and ship their own skills.

Core domain pillars:
- **The library** — agentskills.io-standard skills as portable units of agent behavior
- **The 5 frameworks** — taxonomies that classify what each skill does
- **Cross-mapping** — single skill expressed across multiple frameworks
- **Skill anatomy** — frontmatter + scripts + references that compose a SKILL.md
- **AI-agent integration** — Claude Code, Copilot, Cursor, Gemini CLI, etc.

## 2. Entity catalogue

Keep the type set small and stable.

| type | id pattern | gets its own page? | notes |
|---|---|---|---|
| `concept` | `concept:<kebab>` | yes | core ideas: skill, library, agentskills.io standard, cross-mapping |
| `framework` | `framework:<kebab>` | yes | the 5 frameworks (ATT&CK, NIST CSF, ATLAS, D3FEND, AI RMF); each gets a page |
| `tactic` | `tactic:<framework>-<kebab>` | optional | high-level adversary or defense category within a framework |
| `technique` | `technique:<framework>-<id>` | optional | specific method (e.g. T1078 in ATT&CK); usually grouped, not paged individually |
| `skill` | `skill:<kebab>` | yes (sample only) | a unit of agent behavior; we page sample skills only — not all 754 |
| `domain` | `domain:<kebab>` | optional | security domain category (forensics, malware, IR, cloud, etc.) |
| `pattern` | `pattern:<kebab>` | yes | reusable workflows: cross-mapping, skill design, library install |
| `tool` | `tool:<name>` | yes | tooling: dd, Volatility, apktool, Sentinel, MITRE Navigator, etc. |
| `feature` | `feature:<kebab>` | yes | library capabilities (skill discovery, MCP integration) |
| `person` | `person:<kebab>` | no | skill authors, framework maintainers — usually metadata only |
| `decision` | `decision:<date>-<slug>` | yes | ADRs / authoritative decisions |
| `source` | `source:<kebab>` | no | reference only — links from raw/ |

## 3. Relation catalogue

- `uses` — A consumes B at runtime
- `depends-on` — A cannot function without B
- `composes` — A is built from / orchestrates B
- `alternative-to` — A and B solve overlapping problems
- `extends` — A is a specialisation of B
- `maps-to` — skill A maps to framework technique/category B (the most-used relation in this wiki)
- `attacks-via` — A is an offensive technique using/within B (for ATT&CK / ATLAS pages)
- `defends-against` — A is a defensive countermeasure against B (for D3FEND pages)
- `categorized-as` — A belongs to taxonomy/domain B
- `complements` — A and B are different frameworks that together cover overlapping ground
- `supersedes` — new claim/decision replaces older one (old stays, marked stale)
- `contradicts` — flagged for Lint to resolve
- `cites` — A draws evidence from source B

## 4. Page rules

- One concept per page.
- YAML frontmatter mandatory (see `wiki/_TEMPLATE.md`).
- Every claim has an inline source marker `[src: raw/...]`.
- Wikilinks use entity IDs: `[[concept:foo]]`, not `[[Foo]]`.
- Status: `active` (default), `stale`, `faded`, `orphan`.

## 5. Ingest rules

- Raw source → `raw/YYYY-MM-DD-<slug>.md` untouched.
- Entity extraction runs against §2.
- A new page is created when entity is "yes" in the catalogue _and_ ≥1 non-trivial claim exists.
- Existing page updates: reinforce matching claims (bump confidence), append new ones.

## 6. Confidence and decay

- First observation: `confidence: 0.5`
- Reinforcement (independent source): `conf ← 1 - (1 - conf) * 0.6`
- Decay half-life:
  - `decision`: 365 days
  - `concept`, `pattern`, `feature`, `tool`: 180 days
  - `source`: not applicable (raw is immutable)

## 7. Privacy and secrets

Never written to wiki/ or graph/, redacted in raw/ on detection:
- API keys, tokens, signed URLs
- Passwords, private keys, certificates
- PII beyond `person:` name

Replacement token: `<REDACTED:apikey|token|pii|secret|other>`.

## 8. Training-deck rules

This wiki feeds two HTML training decks (English + Thai) under `slides/`. When a wiki page is updated with a new "deck-worthy" claim, mark the claim with `tag: deck` so Crystallize can find it.
