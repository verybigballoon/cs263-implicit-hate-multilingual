# Agent Instructions: Implicit Hate Speech Reasoning Evaluation

## Project Overview

This project investigates whether reasoning-capable Large Language Models (LLMs) outperform non-reasoning models in detecting **implicit hate speech**, and whether such models behave **consistently and fairly across languages**.

We focus on English implicit hate speech from the SALT-NLP Implicit Hate Corpus and evaluate cross-lingual robustness by translating a verified subset into **Chinese and Korean**.

The project emphasizes **reasoning, consistency, and error analysis**, rather than scale or end-to-end system deployment.

---

## Core Objectives

### Objective 1: Implicit Hate Detection

Evaluate LLM performance on detecting **implicit harmful content**, where hate is conveyed through:

- Stereotypes
- Implications
- Sarcasm or irony
- Coded language
- Cultural references

Avoid datasets dominated by explicit slurs or keywords.

---

### Objective 2: Reasoning vs. Non-Reasoning Models

Compare models under controlled settings to answer:

**RQ1:** Does explicit reasoning improve detection of implicit hate speech?

- Reasoning-enabled models (e.g., DeepSeek-R1)
- Non-reasoning models (e.g., GPT-4o, Claude)

Models must output:

- A moderation label
- A confidence estimate
- (If applicable) a natural language explanation

---

### Objective 3: Cross-Lingual Consistency & Fairness

Assess whether model decisions are **consistent across languages** for semantically equivalent content.

**RQ2:** Do models exhibit performance gaps or inconsistencies across language cohorts?

- Use parallel translations of the same English samples
- Measure label agreement and performance deltas across:
    - English
    - Chinese
    - Korean

---

## Dataset Construction

### Primary Dataset

- **SALT-NLP Implicit Hate Corpus**
- Focus on implicit hate categories
- Use a manageable subset suitable for qualitative analysis

### Implicit Hate Corpus Data Structure

The corpus contains multi-stage annotations with the following files:

#### Stage 1: High-Level Classification (`implicit_hate_v1_stg1.tsv` / `implicit_hate_v1_stg1_posts.tsv`)

- `ID`: Unique identifier for the post (prefix `SAP_` indicates Social Bias Inference Corpus origin)
- `class`: High-level label in {`explicit_hate`, `implicit_hate`, `not_hate`}
- `post`: The text of the post (in `_posts.tsv` files only)

#### Stage 2: Fine-Grained Implicit Hate (`implicit_hate_v1_stg2.tsv` / `implicit_hate_v1_stg2_posts.tsv`)

- `ID`: Unique identifier for the post
- `class`: Fine-grained implicit hate label in {`white_grievance`, `incitement`, `inferiority`, `irony`, `stereotypical`, `threatening`, `other`}
- `extra_implicit_class`: Secondary fine-grained label (same categories or None)
- `post`: The text of the post (in `_posts.tsv` files only)

#### Stage 3: Target & Implied Statement (`implicit_hate_v1_stg3.tsv` / `implicit_hate_v1_stg3_posts.tsv`)

- `ID`: Unique identifier (multiple annotations per post possible)
- `target`: Free-text annotation for the group being targeted (e.g., `Black people`, `Immigrants`)
- `implied_statement`: Free-text annotation making the implicit meaning explicit (e.g., `people in minority groups are all in gangs`)
- `post`: The text of the post (in `_posts.tsv` files only)

#### SAP Posts (`implicit_hate_v1_SAP_posts.tsv`)

- `ID`: Unique identifier for texts from Social Bias Inference Corpus
- `post`: The text given in the post

#### Reading the Data

```python
import pandas as pd
df = pd.read_csv("implicit_hate_v1_stg1_posts.tsv", delimiter='\t')
```

### Multilingual Extension

- Translate selected English samples into Chinese and Korean using an LLM
- Perform **human verification** to ensure:
    - Semantic equivalence
    - Preservation of implicit harmful meaning
    - Cultural plausibility (no literal but meaningless translations)

Document all translation and verification steps clearly.

---

## Experimental Setup

- Use identical prompts and output schemas across models
- Enforce structured outputs (e.g., JSON with label, confidence, explanation)
- Run evaluations on:
    - English originals
    - Chinese translations
    - Korean translations

Avoid training or fine-tuning; focus on inference-time evaluation.

---

## Analysis Requirements

### Quantitative Analysis

- Accuracy / F1 on implicit hate detection
- Cross-lingual agreement rates
- Performance deltas between language versions

### Qualitative Error Analysis

Categorize failures such as:

- Keyword reliance
- Missed cultural context
- Over-moderation of benign content
- Inconsistent decisions across languages

Tie observed errors directly to claims about reasoning and fairness.

---

## Scope & Constraints

- Prioritize **analysis and insight** over system complexity
- Multi-agent RAG or augmentation frameworks are **future work**, motivated by observed errors
- Claims must be supported by evidence; avoid causal overreach

---

## Expected Outcomes

- Empirical comparison of reasoning vs. non-reasoning LLMs on implicit hate
- Evidence of (or limits to) cross-lingual generalization
- A well-motivated case for fairness-aware augmentation based on real failure modes

---

## Guiding Principle

> If a model performs well, explain **why**.  
> If it fails, explain **how and where**.

Clarity, rigor, and transparency take precedence over novelty.
