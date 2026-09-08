# GenZ Wiki

> Documentation for the **GenZ** project — a large-scale Gen Z slang to Standard English translation dataset and AI model.

---

## Overview

GenZ is an open-source project focused on building high-quality language resources for modern internet slang.

The project combines large-scale synthetic data generation, strict deduplication, multi-model validation, and scalable inference pipelines to create a dataset that captures how people actually communicate across social media, messaging apps, gaming communities, and online culture.

Unlike traditional slang dictionaries, GenZ focuses on **context-aware translation**, preserving the original meaning, tone, and conversational intent while converting informal Gen Z expressions into clear Standard English.

---

## What the project includes

- Large-scale Gen Z → Standard English dataset
- Multi-model data generation pipeline
- Automatic deduplication
- Quality validation
- Parallel inference system
- Hugging Face compatible dataset format
- Open-source documentation

---

## Current Dataset

| Metric | Value |
|--------|-------|
| Current samples | 135,000+ |
| Target size | 500,000 |
| Language | English |
| Format | CSV |
| License | Apache 2.0 |

Each dataset row contains:

| Column | Description |
|---------|-------------|
| `instruction` | Translation instruction |
| `input` | Gen Z sentence |
| `output` | Standard English translation |

Example:

| Input | Output |
|-------|--------|
| *Bro got cooked in ranked ngl.* | *He performed very poorly in the ranked match, honestly.* |

---

## Features

### Natural conversations

Examples are written to resemble real conversations rather than dictionary entries.

### Context preservation

Translations preserve meaning instead of performing literal word replacement.

Example:

> "She's lowkey cooked."

becomes

> "She is quietly in serious trouble."

instead of

> "She is secretly cooked."

### Diverse scenarios

The dataset covers:

- School
- Gaming
- TikTok
- Discord
- Relationships
- Family
- Sports
- Shopping
- Food
- Memes
- Internet culture
- Daily conversations

### Large slang vocabulary

The project includes hundreds of modern slang expressions including:

- aura
- rizz
- cooked
- delulu
- no cap
- sigma
- glow up
- NPC
- brainrot
- mogged
- fanum tax
- crash out
- standing on business

---

## Architecture

The data generation pipeline is designed for high throughput while maintaining quality.

```text
Slang Pool
     │
     ▼
Prompt Builder
     │
     ▼
Multiple AI Models
     │
     ▼
JSON Validation
     │
     ▼
Deduplication
     │
     ▼
CSV Dataset
```

The pipeline supports:

- parallel workers
- automatic retries
- backup model rotation
- duplicate filtering
- rate limiting
- incremental dataset growth

---

## Project Structure

```text
GenZ/
├── hello.py
├── genz_dataset.csv
├── corpus.txt
├── tokenizer/
├── model/
├── README.md
└── wiki/
```

---

## Design Goals

The project was built around five principles.

### 1. Realistic language

Generate sentences people actually write.

### 2. Meaning preservation

Translate intent rather than individual words.

### 3. Scale

Support hundreds of thousands of examples.

### 4. Quality

Automatically remove duplicates and malformed outputs.

### 5. Open research

Keep the dataset accessible for researchers, students, and developers.

---

## Use Cases

The dataset can be used for:

- LLM fine-tuning
- Translation systems
- Chatbots
- Educational tools
- NLP research
- Internet language analysis
- Social media understanding
- Prompt engineering

---

## Performance Strategy

The generation system uses multiple language models in parallel.

Features include:

- model validation
- automatic failover
- retry handling
- request scheduling
- worker rotation
- deduplicated writes

This allows continuous dataset generation even when individual models become unavailable.

---

## Roadmap

### Completed

- [x] Large-scale dataset generation
- [x] CSV export
- [x] Deduplication
- [x] Multi-model pipeline
- [x] Hugging Face release

### In Progress

- [ ] 200k dataset milestone
- [ ] Improved quality scoring
- [ ] Automatic evaluation
- [ ] Benchmark suite

### Planned

- [ ] 500k+ dataset
- [ ] Multilingual slang support
- [ ] Fine-tuned translation model
- [ ] Public inference API

---

## Wiki Navigation

| Page | Description |
|------|-------------|
| **Home** | Project overview |
| Dataset | Dataset format and statistics |
| Pipeline | Data generation architecture |
| Models | Supported generation models |
| Quality | Validation and deduplication |
| Evaluation | Benchmark results |
| FAQ | Frequently asked questions |

---

## License

GenZ is released under the **Apache 2.0 License**, allowing both research and commercial use while preserving attribution.

---

## Contributing

Contributions are welcome.

Areas where contributors can help include:

- improving prompts
- expanding slang vocabulary
- reporting translation errors
- evaluation benchmarks
- documentation improvements

Before opening a pull request, please ensure generated examples remain natural, context-aware, and free of duplicate entries.