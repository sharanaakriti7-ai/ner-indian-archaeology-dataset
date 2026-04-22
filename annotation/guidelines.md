# Annotation Guidelines
## NER for Code-Mixed Indian Archaeological Texts (v1.0)

---

## 1. Overview

These guidelines define the rules for annotating Named Entities in code-mixed Indian archaeological texts using the **BIO (Begin–Inside–Outside)** tagging scheme. Texts are drawn from NCERT textbooks, Archaeological Survey of India (ASI) excavation reports, and related academic sources.

---

## 2. BIO Tagging Format

Each token is assigned one of the following tags:
- **B-** : Beginning of a named entity span
- **I-** : Inside (continuation) of a named entity span
- **O** : Outside any entity (default)

Each sentence is separated by a **blank line**. Sentence IDs are marked with a `# Sentence N` comment line.

**File format** (tab-separated):
```
Token<TAB>Label
```

---

## 3. Entity Categories

### 3.1 PER — Historical Period / Dynasty / Era

Covers named chronological entities: periods, dynasties, eras, and dated ranges.

**Examples:**
```
Harappan    B-PER
phase       I-PER

Gupta       B-PER
period      I-PER

2600        B-PER
BCE         I-PER

Late        B-PER
Bronze      I-PER
Age         I-PER
```

**Rules:**
- Tag the full multi-token span including descriptors like "Late", "Early", "Post-"
- Numerical date ranges with units (BCE/CE) are tagged as PER
- Generic words like "period", "phase", "era" are tagged I-PER only when part of a named span

---

### 3.2 LOC — Geographical Location / Site

Covers excavation sites, rivers, regions, and geographical features named in context.

**Examples:**
```
Harappa         B-LOC

Indus           B-LOC
Valley          I-LOC
survey          I-LOC

Mohenjo-daro    B-LOC
```

**Rules:**
- Hyphenated site names are treated as a single token (e.g., `Mohenjo-daro`)
- Descriptors like "mound", "terrace", "riverbed", "course" are I-LOC only when directly following a site name in a compound phrase
- Generic geographic words alone (e.g., "river", "site") are **O**

---

### 3.3 ART — Archaeological Artifact

Covers physical objects recovered during excavation: pottery, ornaments, tools, figurines, seals.

**Examples:**
```
terracotta      B-ART
figurine        O

faience         B-ART
beads           O

carved          B-ART
seal            O
```

**Rules:**
- Only the material/type word is tagged B-ART (e.g., `terracotta`, `bronze`, `faience`, `stone`, `copper`)
- The noun that follows (e.g., "figurine", "bangle") is typically **O** unless it uniquely identifies the artifact type
- `flint` when referring to a tool is tagged B-ART; when referring to the raw material, it is tagged B-MAT

---

### 3.4 MAT — Raw Material / Element

Covers elemental substances, minerals, and raw materials identified via analysis.

**Examples:**
```
copper      B-MAT
bronze      B-MAT
hematite    B-MAT
arsenic     B-MAT
quartz      B-MAT
```

**Rules:**
- Use MAT when the token refers to a substance identified analytically (e.g., by XRF, microscopy)
- Distinguish from ART: `copper axe` → `copper B-ART` (object); `copper content` → `copper B-MAT` (material)
- Multi-word materials: `bronze alloy` → `bronze B-MAT`, `alloy O`

---

### 3.5 CON — Excavation Context

Covers references to specific archaeological context units: trenches, layers, deposits, burials.

**Examples:**
```
trench      B-CON
5           I-CON

layer       B-CON
IV          I-CON

burial      B-CON
pit         I-CON

secondary   B-CON
fill        I-CON
```

**Rules:**
- Tag the context type word as B-CON and its identifier (number, letter, descriptor) as I-CON
- Standalone generic words like "context", "excavation" without a specific identifier are **O**
- "posthole", "sealed deposit", "burnt layer" → tag the descriptive noun as B-CON

---

## 4. Edge Cases

| Situation | Rule |
|-----------|------|
| `bronze mirror` (artifact) | `bronze B-ART`, `mirror O` |
| `bronze patination` (material analysis) | `bronze B-MAT`, `patination O` |
| `flint` used as tool | `B-ART` |
| `flint` as raw material | `B-MAT` |
| `300 BCE layers` (period) | `300 B-PER`, `BCE I-PER`, `layers I-PER` |
| Sentence-ending punctuation `।` | `O` |
| Compound site name `Mohenjo-daro` | Single token `B-LOC` |
| Generic word "site" or "area" alone | `O` |
| Hyphenated period `Post-Gupta` | Single token `B-PER` |

---

## 5. Inter-Annotator Agreement

- All ambiguous tokens were resolved by consensus among two annotators
- Disputed spans (especially ART vs. MAT) were adjudicated using the source sentence's archaeological context
- Minimum Cohen's Kappa target: **κ ≥ 0.80**

---

## 6. What NOT to Tag

- Verbs, prepositions, conjunctions → always **O**
- Generic archaeological nouns without a specific referent (e.g., "excavation", "analysis", "survey") → **O**
- Adverbs and adjectives not part of a named span → **O**
