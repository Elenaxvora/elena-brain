---
title: Elena AILL Research
emoji: 🧠
colorFrom: teal
colorTo: gray
sdk: static
app_file: index.html
pinned: false
short_description: Evidence-first research on persistent memory, local learning and experimental language systems
fullWidth: true
header: default
tags:
  - lifelong-learning
  - continual-learning
  - persistent-memory
  - experimental-ai
---

# Elena AILL Research

**Evidence-first research on persistent memory, local learning, anti-forgetting and experimental language systems.**

[Research website](https://research.elenaxvora.com/) · [English phase archive](https://research.elenaxvora.com/en/phases/) · [Italian phase archive](https://research.elenaxvora.com/it/fasi/) · [Project identity](https://www.elenaxvora.com/)

## Project identity

Elena AILL and AILL Research are research initiatives of the independent **Elena X Vora / ElenaxVora** project, founded by **Stefano Pace**.

- **Elena AILL** is the experimental research project.
- **AILL Research** is the public, evidence-first archive of phases, benchmarks, figures, negative results and documented limitations.
- **research.elenaxvora.com** is the authoritative public research surface.
- This repository and its Hugging Face Space provide a selected technical and visual companion to that archive.

Contact: [info@elenaxvora.com](mailto:info@elenaxvora.com)

## Current verified public state

Elena AILL is not presented as a completed general language model or as a promoted public runtime.

The latest locally verified runtime candidate remains **partial**. Its documented contract covers F900, F901 and F903–F913, with F902 disabled. The observed language path includes text-to-meaning, structured memory and reasoning, planning, F711 lexicalization, Decoder V3 and a verifier. It passed frozen internal controls, while a stricter external Italian evaluation produced **0/86 accepted answers with 100/100 defer**. This result does not demonstrate general language competence.

The public research website currently preserves **849 canonical phase records**. These are historical and experimental records—not 849 components active at the same time.

## Research-lineage boundaries

| Research area | Public classification | What may safely be concluded |
| --- | --- | --- |
| Legacy AILL / PyTorch core | Historical research lineage | Earlier architecture and benchmark work remains documented; it is not automatically the causal path of the latest candidate. |
| GLIA | Historical / offline research | Memory, routing and interference experiments were evaluated in their own recorded scope. GLIA is not presented as the current public runtime. |
| SenzaAdam / Big Brain | Historical / experimental | Documented persistent-memory experiments without Adam and, where verified, without global backward. Not established as the universal optimizer or current causal runtime. |
| Clean Speak / SPEAK-NEW | Experimental output lineage | Controlled-output experiments and Stage 2–6 results remain historical evidence, not proof of the current general response path. |
| Latest local candidate | Partial, not promoted publicly | Internal gates passed, but the external language evaluation remained insufficient for a general runtime claim. |

## 10M persistent-memory benchmark run

The **10M milestone is not a 10-million-parameter model**. It records a persistent-memory streaming run configured with **10,000,000 sample facts**. The learned-fact counter was cumulative because the run resumed an existing state.

| Recorded metric | Value |
| --- | ---: |
| Sample facts in the run | 10,000,000 |
| Cumulative learned facts | 10,833,323 |
| Cells created | 394,856 |
| Cell reuses | 10,438,467 |
| Recall | 0.9883 |
| Anti-forgetting | 1.0000 |
| Average active cells | 1.00 |
| Brain artifact size | 2,358.25 MB |
| Adam | Absent in the documented path |
| Global backward | Disabled in the documented path |

The original run recorded **PASS according to its own criteria**. A later extended suite recorded an **overall FAIL**. These outcomes belong to different evaluation scopes and must not be compressed into the claim “the 10M suite passed.”

## Historical benchmark evidence

The public package contains sanitized project-generated figures for selected historical scopes, including:

- GLIA;
- SenzaAdam / Big Brain;
- Clean Speak / SPEAK-NEW;
- Stage 2–6;
- the historical 1M milestone;
- the 10M sample-fact run.

A figure proves only what its associated report and phase scope support. Historical figures are not evidence that the same component drives the latest candidate.

### Selected figures

#### Architecture lineage

![Historical AILL architecture lineage](./assets/benchmarks/architecture_overview.png)

#### GLIA isolated metrics

![GLIA Core v2 isolated benchmark metrics](./assets/benchmarks/glia_core_v2_metrics.png)

#### Historical SenzaAdam milestone

![Historical SenzaAdam 1M milestone summary](./assets/benchmarks/senza_adam_1m_summary.png)

#### Stage 2–4 historical comparison

![Historical Stage 2 to Stage 4 benchmark comparison](./assets/public-package/charts_gallery/gallery_stage2_stage3_stage4.png)

#### Stage 6 historical evidence package

![Historical Stage 6 self-documentation and ingestion figures](./assets/public-package/charts_gallery/gallery_stage6_selfdoc_ingestion.png)

## What this public repository contains

- the public README;
- a static Hugging Face presentation page;
- sanitized benchmark PNG and WebP assets;
- selected historical visual evidence;
- links to the complete bilingual research archive.

## What remains private

This repository does **not** publish runtime source code, training pipelines, checkpoints, datasets, prompts, traces, hashes, credentials, unpublished implementation details or raw internal JSON/Markdown evidence packages.

The visual Space is not a model endpoint, public API, upload service or operational chat runtime.

## Claims deliberately excluded

This public package does not claim AGI, consciousness, sentience, human-brain simulation, unrestricted natural-language understanding, universal memory, superiority over Transformer systems or humans, or a production-ready public runtime.

Historical component presence does not prove current causal activation, and a phase-level PASS is not a PASS for Elena as a whole.

## Explore the authoritative archive

The complete bilingual archive preserves validated, documented, partial/mixed and failed phases without upgrading negative results for presentation.

- [Elena AILL Research](https://research.elenaxvora.com/)
- [Browse all English phases](https://research.elenaxvora.com/en/phases/)
- [Consulta tutte le fasi italiane](https://research.elenaxvora.com/it/fasi/)
- [Why Elena exists](https://research.elenaxvora.com/en/why-elena/)
- [Perché esiste Elena](https://research.elenaxvora.com/it/perche-elena/)
- [Research disclaimer](https://research.elenaxvora.com/research-disclaimer)
- [Privacy policy](https://research.elenaxvora.com/privacy-policy)

## Maintainer

**Stefano Pace**<br>
Founder, **Elena X Vora / ElenaxVora**<br>
[www.elenaxvora.com](https://www.elenaxvora.com/) · [info@elenaxvora.com](mailto:info@elenaxvora.com)

---

**Evidence first:** historical successes, partial outcomes and failures remain tied to their original benchmark and phase boundaries.
