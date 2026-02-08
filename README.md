# LLM Agent Memory Scoping Review - Data Repository

## Overview

This repository contains the data and materials from the scoping review:

**Storey, A. (2026). Memory Mechanisms in Large Language Model Agents: A Scoping Review of Architectures, Implementations, and Research Gaps.** *ACM Computing Surveys*.

## Description

This scoping review synthesizes 80 peer-reviewed studies published between 2020 and 2026 on memory mechanisms for large language model (LLM) agents, following PRISMA-ScR (Preferred Reporting Items for Systematic Reviews and Meta-Analyses extension for Scoping Reviews) guidelines. The review provides:

- A taxonomy of five primary memory architecture types (episodic, hybrid, semantic, hierarchical, and procedural memory)
- Detailed case studies of foundational systems (MemGPT, Reflexion, Voyager, Generative Agents)
- Analysis of implementation patterns across 37 open-source systems
- Identification of seven critical research gaps
- Performance synthesis showing 60-191% improvements over baseline LLMs

## Data Files

| File | Description |
|------|-------------|
| `papers_full.json` | Complete metadata for all 80 included studies |
| `prisma_counts.json` | PRISMA flow diagram counts at each screening stage |
| `extraction_form.md` | Data extraction template and coding rules |

## Search Strategy

**Databases searched:** OpenAlex, arXiv
**Search date:** February 7, 2026

### Search Queries

The following seven queries were used:

1. "LLM agent memory"
2. "large language model memory retrieval"
3. "language agent episodic memory"
4. "LLM long-term memory"
5. "autonomous agent memory architecture"
6. "conversational AI memory"
7. "retrieval augmented language agent"

Additionally, 12 seed papers were included representing known high-impact works.

## PRISMA Flow Summary

| Stage | Records |
|-------|---------|
| **Identification** | |
| OpenAlex records | 540 |
| arXiv records | 400 |
| Seed papers | 12 |
| **Total identified** | **952** |
| **Screening** | |
| Duplicates removed | 110 |
| Records screened | 842 |
| Records excluded (title/abstract) | 380 |
| **Eligibility** | |
| Full-text assessed | 462 |
| Excluded after full-text | 382 |
| **Included** | |
| Studies in review | **80** |
| PDFs downloaded | 37 |

## Inclusion/Exclusion Criteria

### Inclusion Criteria

1. Describes memory mechanisms for LLM-based agents (GPT-3 or later, LLaMA, Claude, or equivalent foundation models)
2. Presents novel architecture, system, or empirical evaluation
3. Published 2020-2026
4. Written in English
5. Full text accessible

### Exclusion Criteria

1. Pure prompt engineering without explicit memory structures
2. Non-LLM agents (classical RL, rule-based systems)
3. RAG systems without agent capabilities (single-turn QA)
4. Position papers, editorials, or surveys without novel contribution
5. Duplicate publications or preprint versions of published work

## Citation

If you use this data, please cite:

```bibtex
@article{storey2026memory,
  title={Memory Mechanisms in Large Language Model Agents: A Scoping Review of Architectures, Implementations, and Research Gaps},
  author={Storey, Aaron},
  journal={ACM Computing Surveys},
  year={2026},
  publisher={ACM}
}
```

## License

This dataset is released under the [CC-BY 4.0 License](https://creativecommons.org/licenses/by/4.0/).

You are free to:
- **Share** - copy and redistribute the material in any medium or format
- **Adapt** - remix, transform, and build upon the material for any purpose, even commercially

Under the following terms:
- **Attribution** - You must give appropriate credit, provide a link to the license, and indicate if changes were made.

## Contact

Aaron Storey
Clarkson University
storeya@clarkson.edu

## Repository

GitHub: [astoreyai/llm-memory-scoping-review](https://github.com/astoreyai/llm-memory-scoping-review)
