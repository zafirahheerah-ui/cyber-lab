# 🤖 AI Workflow – Sequential CTI Extraction Pipeline

## 📌 1. Overview

The Human-in-the-Loop CTI Annotation Studio uses three specialised AI stages to extract and evaluate Cyber Threat Intelligence (CTI) from unstructured documents.

Each stage has its own prompt and tailored few-shot examples. The pipeline can use the same AI model across all three stages or different models depending on the task and configuration.

This document focuses on model configuration, prompt engineering, confidence scoring, structured outputs and the examples used to guide the models. For the application architecture, refer to the [System Architecture](system-architecture.md).

## ⚙️ 2. AI Model Configuration

The pipeline supports experimentation with different AI models and providers. Models can be assigned independently to the three stages, allowing different configurations to be explored.

| AI Stage | Responsibility |
|---|---|
| 🔍 Entity Extraction | Identifies cybersecurity entities and provides confidence scores. |
| 🔗 Relationship Extraction | Identifies relationships and proposes structured claims. |
| ⚖️ Claim Evaluation | Assesses claim support and identifies supporting evidence. |

### 🧠 Model Providers and Selection

The project experimented with different AI providers and execution environments:

- **NVIDIA AI Services:** Hosted models were explored, with Nemotron 120B (12B active parameters) selected as the final model configuration.
- **Google Gemma:** Explored for CTI extraction and processing.
- **Ollama:** Used as a local environment for running and experimenting with AI models.

The configurable approach allows models to be changed without requiring each stage to use the same model.

## 📝 3. Prompt Engineering

Each stage uses a dedicated prompt tailored to its specific task. Although the same model can be used across multiple stages, the instructions differ according to the expected output.

The prompts define the model instructions, permitted categories, expected information and output structure.

### 🔍 3.1 Entity Extraction Prompt

The entity extraction prompt instructs the model to identify cybersecurity entities from the source text and classify them according to the defined entity categories.

It also requests confidence scores for the identified entities.

**Prompt:** [View Entity Extraction Prompt – Add GitHub Link](PASTE_ENTITY_PROMPT_LINK_HERE)

### 🔗 3.2 Relationship Extraction Prompt

The relationship extraction prompt instructs the model to use the entities identified from the corresponding text chunk and identify relationships supported by the source text.

It guides the model to generate structured claims using the permitted relationship categories.

**Prompt:** [View Relationship Extraction Prompt – Add GitHub Link](PASTE_RELATIONSHIP_PROMPT_LINK_HERE)

### ⚖️ 3.3 Claim Evaluation Prompt

The claim evaluation prompt instructs the AI judge to examine the original text chunk together with the claims proposed from that same chunk.

It assesses whether each claim is supported by the source text and requests a confidence score and the exact supporting evidence span.

**Prompt:** [View Claim Evaluation Prompt – Add GitHub Link](PASTE_CLAIM_EVALUATION_PROMPT_LINK_HERE)

## 📊 4. Entity Confidence and Python Validation

During entity extraction, the AI model provides a confidence score for each identified entity. This score represents the model's confidence in its extraction.

Python then performs validation on the generated entity outputs to ensure they follow the expected structure and schema.

Validation includes:

- Checking that required fields are present.
- Checking that values have the expected data types.
- Ensuring entity types belong to the permitted categories.
- Checking that confidence scores are numeric and within the expected range of 0 to 1.

For example, an illustrative entity extraction output could look like:

| Extracted Entity | Entity Type | Confidence |
|---|---|---:|
| Example Threat Actor | threat_actor | 0.92 |
| Example Malware | malware | 0.87 |
| Example Vulnerability | vulnerability | 0.78 |

These values are illustrative only. Python validates the returned values; it does not calculate the AI model's confidence scores.

## 📚 5. Few-Shot Examples

Each AI stage has tailored few-shot examples that demonstrate the expected input and output format.

These examples guide the models towards the required entity classifications, relationship structures and claim evaluation outputs.

The examples are maintained separately from the prompts, making them easier to review and update.

**🔍 Entity Extraction Examples:** [View Examples – Add GitHub Link](PASTE_ENTITY_EXAMPLES_LINK_HERE)

**🔗 Relationship Extraction Examples:** [View Examples – Add GitHub Link](PASTE_RELATIONSHIP_EXAMPLES_LINK_HERE)

**⚖️ Claim Evaluation Examples:** [View Examples – Add GitHub Link](PASTE_CLAIM_EXAMPLES_LINK_HERE)

## 🔄 6. Sequential Model Coordination

Although each stage has a separate prompt and task, the three stages are connected through the information they produce.

| Stage | Output Used by the Following Stage |
|---|---|
| 🔍 Entity Extraction | Identified entities and associated confidence scores. |
| 🔗 Relationship Extraction | Proposed relationships and structured claims. |
| ⚖️ Claim Evaluation | Evaluated claims, confidence scores and supporting evidence. |

The corresponding source text chunk is retained throughout the stages so that extracted information remains associated with its original evidence.

## 🧩 7. Structured Output and Schema Alignment

The prompts guide the models to return structured outputs that follow the project schema.

A STIX 2.1-inspired schema defines the permitted entity and relationship categories. This provides a consistent structure for the information exchanged between the AI stages.

## 🎯 8. Summary

The AI implementation combines configurable models, dedicated prompts, tailored few-shot examples and structured outputs.

This approach allows each stage to perform a specialised task while supporting experimentation with different models and maintaining consistency across the extraction pipeline.
