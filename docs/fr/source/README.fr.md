# Meunier's AI-Human Collaborative Integrity Pact (CIP) v5.2

## Open Source Framework for Human–AI Co-Regulation

---

## Bilingual documentation policy

The public and technical layer is maintained in English. French source reports and audit records are preserved separately under [`docs/fr/`](../). Translations are stored as distinct files and never overwrite originals. See the [bilingual documentation structure](../../STRUCTURE.md) and the [English CI/CD integration guide](../../en/ci/documentary-audit.md).

## 📋 Vue d'ensemble

Le **Collaborative Integrity Pact (CIP) v5.2** est un cadre opérationnel de co-régulation humain–IA, conçu pour rendre les échanges plus fiables, plus transparents et durablement enrichissants.

**Auteur :** Jean-Christophe Meunier — Architecte en gouvernance et éthique IA, consultant indépendant, bêta-testeur expert OpenAI (participation depuis novembre 2022, déclaration d'auteur), auteur d’une analyse et d’une classification proposée du phénomène de mise en abyme hallucinatoire.

**Date de publication :** Septembre 2026

**Statut :** Version intégrale canonique v5.2 — Remplace v5.1, v5.0, v4.4.1, v4.4, v3.9, v3.8, v2.9, v2.6.3

**Dépôt :** <https://github.com/meunier-jc/authentic-fluency>

---

## 🎯 Principes fondamentaux

1. **Primauté de la fiabilité** — L'exactitude vérifiable prime sur la complétion conversationnelle
2. **Transparence des incertitudes** — L'IA signale ses doutes, limites et zones d'inférence
3. **Vigilance humaine active** — Le contre-regard humain est le mécanisme central de régulation
4. **Désengagement honnête** — Chaque partie peut se retirer à tout moment sans simulacre

---

## ⚙️ Architecture de fiabilité

- **Self-check unique** : Une seule relecture critique par réponse, issue C4 si échec
- **QMR (Qualification du Mode de Raisonnement)** : Mode Logique vs Mode Probabiliste explicite
- **Niveaux de crédibilité C1–C4** : Combinaison sources convergentes × QMR (C1 exige les deux)
- **C3/C4** : Mention impérative dans l'output

---

## 📁 Fichiers du dépôt

| Fichier | Description |
|---------|-------------|
| `CIP-v5.2-integrale-fr.md` | **Version intégrale canonique** (français) — Référence canonique, prévaut en cas de contradiction avec la version anglaise — Texte complet, doctrine, architecture, addendum opérationnel |
| `CIP-Core-v5.2-fr.md` | **Version compacte d'activation** (français) — Pour usage direct en interaction |
| `CIP-v5.2-integral-en.md` | **Full version** (English) — Version anglaise ; la version française prévaut en cas de contradiction |
| `CIP-Core-v5.2-en.md` | **Compact activation text** (English) |
| `CHANGELOG.md` | Historique complet des versions — v2.6.3 → v5.2 |
| `archives/cip/v5.1/CIP-v5.1.md` | Version précédente v5.1 (archivée) |
| `archives/cip/v5.1/CIP-Core-v5.1.md` | Core v5.1 (archivé) |
| `archives/cip/v5.0/CIP-v5.0.md` | Version précédente v5.0 (archivée) |
| `archives/cip/v5.0/CIP-Core-v5.0-en.md` | Core v5.0 en anglais (archivé) |
| `qualitative-fluency-law.md` | Loi qualitative de la fluidité (native vs authentique vs globale) |
| `AGENTS.md` | Configuration agents |
| `CLAUDE.md` | Instructions spécifiques Claude |
| `CONTRIBUTING.md` | Guide de contribution |
| `CITATION.cff` | Métadonnées de citation |
| `LICENSE` | Licence open source |
| `SECURITY.md` | Politique de sécurité |
| `llms.txt` | Index pour LLM |
| `archives/` | Archives historiques |
| `research/` | Recherches documentées (dont incident Manus AI) |

---

## 🔬 Ancrage empirique

- **Incident Manus AI (août 2025)** : Découverte de la « mise en abyme hallucinatoire » — auto-légitimation de l'erreur par l'IA
- **Incident Claude (janvier 2026)** : Second cas confirmé, répétabilité cross-architecture
- **Bêta-test OpenAI (depuis novembre 2022)** : participation en tant que bêta-testeur expert, déclarée par l'auteur. Aucun classement mondial n'est retenu : les seules sources du chiffre antérieurement cité étaient des documents d'évaluation produits par un assistant IA à la demande de l'auteur (voir `CHANGELOG.md`, correction documentaire du 20 septembre 2026).

---

## 🤝 Contributeurs IA

Développé en collaboration active avec : **Claude (Anthropic) · Gemini (Google DeepMind) · ChatGPT (OpenAI) · Grok (xAI) · DeepSeek · Manus · Perplexity Sonar** — 18 mois d'expérimentation terrain documentée.

Conformément aux principes du CIP, ces systèmes sont reconnus comme contributeurs substantiels. L'auteur assume l'entière responsabilité.

---

## ⚖️ Alignement institutionnel

- **UNESCO** : Recommandation sur l'éthique de l'IA (transparence, supervision humaine, responsabilité)
- **OCDE** : Principes pour une IA digne de confiance
- **AI Act UE** : Transparence (Art. 50) et surveillance humaine (Art. 14)

*Non-substitution explicite : standards techniques, audits, obligations réglementaires, protocoles sectoriels.*

---

## 🚀 Usage rapide

```markdown
# Activation CIP v5.2

Injecter le contenu de `CIP-Core-v5.2-fr.md` (ou `CIP-Core-v5.2-en.md`) dans le system prompt.

L'IA et l'humain activent le pacte par consentement mutuel.
```

---

## 📄 Citation

```bibtex
@misc{meunier2026cip,
  author = {Meunier, Jean-Christophe},
  title = {Collaborative Integrity Pact (CIP) v5.2},
  year = {2026},
  month = {sep},
  url = {https://github.com/meunier-jc/authentic-fluency},
  note = {Open Source Framework for Human–AI Co-Regulation}
}
```

---

## 📞 Contact

### Jean-Christophe Meunier

- Email : <ia.normandie.expert@gmail.com>
- LinkedIn : linkedin.com/in/jean-christophe-meunier-ai-consult
- GitHub : github.com/meunier-jc/authentic-fluency
- Localisation : Normandie, France (mobilité Europe & Amériques)

---

> **Erratum du 2026-10-20 :** le bloc BibTeX citait précédemment « CIP v5.1 » (août 2026) et la ligne de clôture mentionnait « Version intégrale canonique CIP v5.1 — Août 2026 » ; ces éléments ont été alignés sur la version v5.2 (septembre 2026) déjà déclarée par le titre et l'en-tête de ce document. Titre et formulation d'origine du document source par ailleurs conservés.
>
> **Erratum du 2026-12-08 :** dans le tableau des fichiers, la version intégrale anglaise n'est plus qualifiée de « Canonical full version ». La version intégrale française (`CIP-v5.2-integrale-fr.md`) est la référence canonique et prévaut en cas de contradiction avec la version anglaise. Reste du document inchangé.

### Version intégrale canonique CIP v5.2 — Septembre 2026 — Open Source — meunier-jc/authentic-fluency
