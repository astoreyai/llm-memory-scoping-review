# Data Extraction Form

## Overview

This document describes the data extraction process for the scoping review "Memory Mechanisms in Large Language Model Agents." Two reviewers independently extracted data from each included study using the standardized form below.

## Extracted Variables

### Bibliographic Data

| Variable | Description | Data Type |
|----------|-------------|-----------|
| `id` | Unique identifier (arXiv ID or OpenAlex ID) | String |
| `title` | Full paper title | String |
| `authors` | List of author names | Array[String] |
| `year` | Publication year | Integer (2020-2026) |
| `venue` | Publication venue (conference, journal, or arXiv) | String |
| `doi` | Digital Object Identifier (if available) | String |
| `url` | Paper URL | String |
| `citation_count` | Number of citations at time of search | Integer |
| `source` | Database source (openalex, arxiv) | String |
| `publication_date` | Full publication date | Date (YYYY-MM-DD) |

### Memory Architecture Classification

| Variable | Description | Data Type |
|----------|-------------|-----------|
| `memory_type` | Primary memory architecture type | Categorical |
| `is_seed` | Whether paper was a seed paper | Boolean |
| `pdf_downloaded` | Whether PDF was successfully retrieved | Boolean |

### Additional Extraction (from full text)

| Variable | Description | Data Type |
|----------|-------------|-----------|
| `storage_mechanism` | Type of storage used | Categorical |
| `retrieval_strategy` | Retrieval approach | Categorical |
| `base_model` | Foundation model used | Categorical |
| `evaluation_tasks` | Task domains evaluated | Array[String] |
| `performance_metrics` | Metrics reported | Array[String] |
| `effect_size` | Cohen's d (if computable) | Float |
| `code_available` | Code/data availability status | Categorical |
| `quality_score` | Overall quality assessment (0-5) | Integer |

## Memory Architecture Coding Rules

Memory architecture type was coded independently by two reviewers (Cohen's kappa = 0.81).

### Hierarchical Memory (Code: hierarchical)

**Definition:** Multi-tier storage with explicit distinction between memory levels having different access speeds, capacities, and retention policies.

**Indicators:**
- Explicit tiered architecture (e.g., working memory, long-term memory, archival memory)
- Automatic paging or management between tiers
- Operating system or cache-inspired design
- Recursive abstraction or summarization across levels

**Exemplar systems:** MemGPT, RAPTOR, StreamingLLM, LongMem, HiAgent

### Episodic Memory (Code: episodic)

**Definition:** Storage of timestamped experiences enabling learning from past interactions through retrieval of relevant prior episodes.

**Indicators:**
- Temporal indexing of memories
- Storage of complete interaction episodes or experiences
- Recency-based retrieval weighting
- Self-reflection or experience replay mechanisms
- Learning from failure through stored feedback

**Exemplar systems:** Reflexion, Generative Agents, ExpeL, Think-in-Memory

### Semantic Memory (Code: semantic)

**Definition:** Structured knowledge representations supporting fact storage, symbolic reasoning, and precise retrieval.

**Indicators:**
- Explicit knowledge structures (graphs, databases, ontologies)
- Knowledge triplet extraction
- SQL or structured query-based retrieval
- Vector store with semantic embeddings
- Document-level knowledge base

**Exemplar systems:** ChatDB, RET-LLM, RAG, GraphRAG, HippoRAG

### Procedural Memory (Code: procedural)

**Definition:** Accumulation of reusable skills as executable code or action sequences.

**Indicators:**
- Storage of executable functions or code
- Skill library architecture
- Tool use learning and accumulation
- API or function call learning
- Skill composition or chaining

**Exemplar systems:** Voyager, Toolformer, ToolLLM, Gorilla

### Hybrid Memory (Code: hybrid)

**Definition:** Integration of two or more memory types with dynamic arbitration between them.

**Indicators:**
- Explicit combination of multiple memory types
- Adaptive memory organization
- Multi-backend storage support
- Cognitive architecture framework
- Dynamic memory type selection

**Exemplar systems:** A-MEM, Mem0, CoALA, Self-RAG, AutoGen

### Coding Decision Rules

1. **Primary type only:** Each study is assigned one primary memory type based on the dominant architecture described.

2. **Hybrid threshold:** A study is coded as "hybrid" only if it explicitly integrates two or more distinct memory types with deliberate arbitration between them.

3. **Ambiguous cases:** When architecture spans categories, code based on:
   - Authors' own terminology and framing
   - Which aspect receives the most detailed treatment
   - Discussion between reviewers to reach consensus

4. **Disagreement resolution:** Initial disagreements (kappa = 0.81) were resolved through:
   - Review of full paper by both reviewers
   - Discussion of specific indicators present
   - Consensus coding with documented rationale

## Quality Assessment Criteria

Adapted from QUADAS-2 for computational research.

| Criterion | Score | Description |
|-----------|-------|-------------|
| Research question clarity | 0-1 | Problem statement and objectives clearly defined |
| Methodological reproducibility | 0-1 | Sufficient detail for replication |
| Evaluation appropriateness | 0-1 | Metrics match claimed contributions |
| Limitations acknowledged | 0-1 | Authors discuss constraints and threats |
| Code/data availability | 0-1 | Resources for verification available |

**Quality classification:**
- High quality: 4-5 points (n=28, 35%)
- Medium quality: 2-3 points (n=40, 50%)
- Low quality: 0-1 points (n=12, 15%)

## Storage Mechanism Categories

| Category | Description |
|----------|-------------|
| `vector_store` | Embedding-based storage (FAISS, Pinecone, ChromaDB) |
| `database` | Relational or graph database (SQL, Neo4j) |
| `file_system` | File-based storage |
| `in_context` | Stored directly in LLM context window |
| `key_value` | Key-value store (Redis, etc.) |
| `mixed` | Combination of storage types |

## Retrieval Strategy Categories

| Category | Description |
|----------|-------------|
| `semantic_similarity` | Embedding cosine similarity |
| `recency` | Time-based weighting (most recent first) |
| `importance` | Importance scoring (LLM-judged or heuristic) |
| `keyword` | BM25 or keyword matching |
| `hybrid` | Combination of strategies |
| `structured_query` | SQL or graph query |

## Base Model Categories

| Category | Description |
|----------|-------------|
| `gpt4` | GPT-4, GPT-4 Turbo |
| `gpt3.5` | GPT-3.5 Turbo, ChatGPT |
| `claude` | Claude 1, 2, 3 variants |
| `llama` | LLaMA, LLaMA 2, LLaMA 3 |
| `open_source` | Other open-source models (Mistral, Mixtral, etc.) |
| `multiple` | Multiple models tested |

## Inter-Rater Reliability

Cohen's kappa was computed for key categorical variables:
- Memory architecture type: kappa = 0.81 (substantial agreement)
- Title/abstract screening: kappa = 0.73 (substantial agreement)

Disagreements were resolved through discussion between reviewers.
