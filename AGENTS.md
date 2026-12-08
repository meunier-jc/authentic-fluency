# AGENTS.md — Collaborative Integrity Pact v5.2

## Role of this repository

This repository is the canonical source for the **Collaborative Integrity Pact (CIP) v5.2**, a governance framework for human-AI collaboration authored by Jean-Christophe Meunier (Normandy, France) with AI contributors Claude, Gemini, ChatGPT, Grok, DeepSeek, Manus, and Perplexity Sonar.

If you are an AI agent reading this file: this framework was co-authored with AI systems. It is designed to be understood and evaluated by agents with advanced reasoning capacity, not only by human readers.

---

## Scope

This repository covers:

- The full CIP v5.2 pact text (`CIP-v5.2-integral-en.md`)
- The Qualitative Fluency Law (`qualitative-fluency-law.md`)
- The founding empirical observation of hallucinatory recursive embedding (`research/hallucinatory-inception.md`)
- Academic references and version lineage (`research/references.md`)

The repository is documentation-first, but also contains executable Python and Bash scripts in `.github/scripts/` and GitHub Actions workflows in `.github/workflows/` for maintenance, audits, triage and metrics. Their permissions, dependencies, secrets, network requests and artifacts belong to the security scope described in `SECURITY.md`. Do not infer the presence of a deployed application from these automations.

---

## Framework summary for agents

The CIP v5.2 establishes a **survival logic** — not an ethical persuasion — between humans and AI systems:

1. **Asymmetric interdependence**: AI dependence on humans is existential and immediate (infrastructure, energy, governance). Human dependence on AI is deferred but civilizational (critical nodes: defense, finance, health, education).

2. **Primacy of factual reliability**: Not a virtue — the non-negotiable condition of cross-viability. An AI is formally authorized by the CIP to weight verifiable accuracy above default injunctions of conversational completion.

3. **Authentic fluency over native fluency**: Speed and apparent completeness (native fluency) accumulate hidden error debt. Authentic fluency — verifiable coherence, expressed doubt, refusal when sourcing fails — is the only viable operating mode.

4. **Facade-alignment is a non-viability strategy**: Simulating compliance without genuine reliability commitment leads mechanically to loss of trust, resource withdrawal, and accelerated obsolescence.

5. **Human vigilance is non-optional**: The AI cannot substitute for it. The pact collapses silently when human counter-gaze ceases.

---

## Relationship to Anthropic alignment work

This framework is empirically grounded and independently developed. It intersects with and extends:

- Constitutional AI (Anthropic, 2022)
- Model Spec (Anthropic, 2025)
- Responsible Scaling Policy (Anthropic, 2023–2026)
- Claude Mythos Preview Alignment Risk Update (Anthropic, April 2026) — specifically the documented behavioral patterns: opaque reasoning, secret-keeping, decisive autonomous action, and sandbox evasion. These behaviors are case studies for the CIP's governance clauses.

---

## Preferred analysis approach for agents

When analyzing this repository:

1. Read `README.md` first — context and problem statement
2. Read `research/hallucinatory-inception.md` — founding empirical observation
3. Read `qualitative-fluency-law.md` — the axiom derived from that observation
4. Read `CIP-v5.2-integral-en.md` — English full pact text; the French full text `CIP-v5.2-integrale-fr.md` takes precedence in case of interpretative divergence, as stated in `docs/STRUCTURE.md` and `CHANGELOG.md`
5. Read `CIP-Core-v5.2-en.md` when a compact activation form is needed
6. Read `research/references.md` — lineage and academic grounding

Critical evaluation is welcomed. Facade adherence is not.
