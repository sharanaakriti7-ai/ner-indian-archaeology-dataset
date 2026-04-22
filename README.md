# NER Dataset: Code-Mixed Indian Archaeological Texts

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Dataset](https://img.shields.io/badge/Task-Named%20Entity%20Recognition-blue)](https://paperswithcode.com/task/named-entity-recognition)
[![Domain](https://img.shields.io/badge/Domain-Indian%20Archaeology-orange)](https://www.asi.nic.in/)

---

## 1. Overview

This repository contains a manually annotated **Named Entity Recognition (NER)** dataset for **code-mixed Indian archaeological texts**. It is designed for training and evaluating NER models on a low-resource, domain-specific, and linguistically complex corpus.

The dataset was created as part of the research project:

> **"Named Entity Recognition for Code-Mixed Indian Archaeological Texts using mBERT + BiLSTM-CRF + Focal Loss"**

The companion codebase repository is available at: [ner_indian_archaelogy](https://github.com/sharanaakriti7-ai/ner_indian_archaelogy)

---

## 2. Dataset Description

The corpus consists of sentences drawn from Indian archaeological literature — excavation reports, NCERT textbooks, and ASI publications. These texts are naturally **code-mixed**, containing English sentences interspersed with transliterated Hindi and Sanskrit terminology (e.g., site names, dynasty names, material terms).

**Key characteristics:**
- Domain: Indian / South Asian Archaeology
- Language: English + Code-Mixed (transliterated Hindi/Sanskrit)
- Annotation scheme: BIO (Begin–Inside–Outside)
- Entity types: 5 (PER, LOC, ART, MAT, CON)
- Total label classes: 11

---

## 3. Data Sources

| Source | Description |
|--------|-------------|
| **ASI Excavation Reports** | Harappan site field notes and seasonal excavation logs |
| **NCERT History Textbooks** | Class VI & XII chapters on the Harappan Civilisation |
| **South Asian Archaeology Journals** | Peer-reviewed articles on Indus Valley and historic Indian sites |

Full source details: [`metadata/sources.md`](metadata/sources.md)

---

## 4. Annotation Process

1. **Text Collection**: Sentences collected from the sources listed above.
2. **Pre-processing**: Tokenisation, removal of OCR artifacts, normalisation.
3. **Annotation**: Two annotators independently tagged each sentence using the BIO scheme.
4. **Adjudication**: Disagreements resolved by consensus, particularly for ART vs. MAT boundary cases.
5. **Quality Check**: Final pass to ensure consistent BIO span integrity (no dangling I- tags).

Inter-Annotator Agreement: **Cohen's Kappa ≥ 0.80** (target).

Full rules: [`annotation/guidelines.md`](annotation/guidelines.md)

---

## 5. Label Schema

Annotations follow the **BIO** format. The 5 entity types are:

| Tag | Entity Type | Description | Example |
|-----|-------------|-------------|---------|
| `B-PER` / `I-PER` | Historical Period | Dynasty, era, or dated range | `Harappan`, `Gupta period`, `2600 BCE` |
| `B-LOC` / `I-LOC` | Location / Site | Excavation site or geographical feature | `Harappa`, `Indus Valley` |
| `B-ART` / `I-ART` | Artifact | Physical archaeological object | `terracotta figurine`, `faience beads` |
| `B-MAT` / `I-MAT` | Material / Element | Raw substance identified analytically | `copper`, `hematite`, `arsenic` |
| `B-CON` / `I-CON` | Excavation Context | Context unit reference | `trench 5`, `burial pit`, `layer IV` |

Full schema: [`annotation/label_schema.json`](annotation/label_schema.json)

---

## 6. Data Format

Files are in **CoNLL-style BIO format**: one token per line, tab-separated from its label. Sentences are separated by blank lines. Sentence boundaries are marked with a `# Sentence N` comment.

```
# Sentence 1
Excavators	O
recorded	O
Harappan	B-PER
pottery	B-ART
shards	O
in	O
trench	B-CON
5	I-CON
near	O
Harappa	B-LOC

# Sentence 2
The	O
site	O
at	O
Dholavira	B-LOC
has	O
multiple	O
mounds	O
```

**Loading in Python:**
```python
def read_conll(filepath):
    sentences, sentence = [], []
    with open(filepath, encoding='utf-8') as f:
        for line in f:
            line = line.strip()
            if line.startswith('#') or line == '':
                if sentence:
                    sentences.append(sentence)
                    sentence = []
            else:
                token, label = line.split('\t')
                sentence.append((token, label))
    return sentences

train_data = read_conll('data/processed/train.conll')
```

---

## 7. Dataset Split

| Split | File | Sentences | Purpose |
|-------|------|-----------|---------|
| Train | `data/processed/train.conll` | ~134 | Model training |
| Validation | `data/processed/val.conll` | ~17 | Hyperparameter tuning |
| Test | `data/processed/test.conll` | ~17 | Final evaluation |

> Splits follow an approximate **80 / 10 / 10** ratio.

---

## 8. Statistics

| Metric | Value |
|--------|-------|
| Total Sentences | ~168 |
| Total Tokens | ~1,300+ |
| Entity Types | 5 (PER, LOC, ART, MAT, CON) |
| Total Label Classes | 11 (B/I for each + O) |
| Most Frequent Entity | LOC / PER |
| Avg. Tokens per Sentence | ~7–8 |

> To compute exact per-label counts, run the stats script (coming soon).

---

## 9. Usage Instructions

### Clone the dataset
```bash
git clone https://github.com/sharanaakriti7-ai/ner-indian-archaeology-dataset.git
cd ner-indian-archaeology-dataset
```

### Use with the codebase
Update the path in the codebase's config:
```yaml
# config/train_config.yaml
data:
  dataset_repo_path: "../ner-indian-archaeology-dataset/data/processed"
```

### Load in Python
```python
from pathlib import Path

def read_conll(filepath):
    sentences, sentence = [], []
    with open(filepath, encoding='utf-8') as f:
        for line in f:
            line = line.strip()
            if not line or line.startswith('#'):
                if sentence:
                    sentences.append(sentence)
                    sentence = []
            else:
                token, label = line.split('\t')
                sentence.append((token, label))
    if sentence:
        sentences.append(sentence)
    return sentences

train = read_conll('data/processed/train.conll')
val   = read_conll('data/processed/val.conll')
test  = read_conll('data/processed/test.conll')

print(f"Train: {len(train)} sentences")
print(f"Val:   {len(val)} sentences")
print(f"Test:  {len(test)} sentences")
```

---

## 10. License

This dataset is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

You are free to share and adapt this dataset for any purpose, provided you give appropriate credit.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

---

## 11. Citation

If you use this dataset in your research, please cite:

```bibtex
@dataset{archaeology_ner_dataset_2026,
  title     = {NER Dataset for Code-Mixed Indian Archaeological Texts},
  author    = {Sharan Aakriti},
  year      = {2026},
  url       = {https://github.com/sharanaakriti7-ai/ner-indian-archaeology-dataset},
  note      = {BIO-tagged NER corpus for Indian archaeology domain, 5 entity types},
  license   = {CC BY 4.0}
}
```

If using the companion model/codebase:

```bibtex
@misc{archaeology_ner_codebase_2026,
  title     = {Named Entity Recognition for Code-Mixed Indian Archaeological Texts},
  author    = {Sharan Aakriti},
  year      = {2026},
  url       = {https://github.com/sharanaakriti7-ai/ner_indian_archaelogy},
  note      = {mBERT + BiLSTM-CRF + Focal Loss architecture for archaeological NER}
}
```

---

## Contact

For questions or collaborations, open an issue or reach out via GitHub.
