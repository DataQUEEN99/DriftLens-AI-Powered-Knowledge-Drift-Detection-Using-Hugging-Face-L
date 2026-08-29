# DriftLens — AI-Powered Knowledge Drift Detection

> **Detect how knowledge changes — not just how text changes.**

DriftLens is an AI-powered document intelligence system that detects **knowledge drift** between two versions of a document.

Instead of relying on simple keyword or string comparison, DriftLens uses **Hugging Face Transformer models** to semantically compare claims and identify information that is:

* **New**
* **Changed**
* **Removed**
* **Unchanged**

It then calculates an overall **Knowledge Drift Score**, evaluates the potential impact of changes, and visualizes the results through interactive charts and a knowledge-change graph.

---

## Project Overview

Information changes constantly.

Documentation gets updated.
APIs evolve.
Policies change.
Research findings are revised.
Product specifications are modified.

Traditional document comparison can tell you that two pieces of text are different.

DriftLens attempts to answer the more useful question:

> **"What actually changed in the knowledge contained within these documents?"**

### Example

**Previous document**

```text
The model accuracy is 87%.
The API uses version 1.
The system supports 100 requests per second.
```

**Updated document**

```text
The model accuracy is 93%.
The API uses version 3.
The system supports 100 requests per second.
Real-time inference is now supported.
```

DriftLens identifies:

```text
CHANGED
87% → 93%

CHANGED
API v1 → API v3

UNCHANGED
100 requests per second

NEW
Real-time inference
```

---

# Key Features

## 1. Semantic Document Comparison

DriftLens does not depend on exact word matching.

It converts claims into numerical representations using a Hugging Face Transformer model and compares their semantic similarity.

```text
Old Claim
    ↓
Transformer
    ↓
Embedding
    ↓
Semantic Similarity
    ↑
Embedding
    ↑
Transformer
    ↑
New Claim
```

This allows the system to recognize that differently worded statements can describe the same underlying information.

---

## 2. Knowledge Drift Classification

Each detected claim is categorized as:

| Category  | Meaning                                                   |
| --------- | --------------------------------------------------------- |
| NEW       | Information appears only in the new document              |
| CHANGED   | Existing information has materially changed               |
| REMOVED   | Previous information no longer has a matching replacement |
| UNCHANGED | Information remains semantically consistent               |

---

## 3. Natural Language Inference

DriftLens uses a Hugging Face Natural Language Inference model to compare related claims.

The system evaluates relationships such as:

```text
ENTAILMENT
CONTRADICTION
NEUTRAL
```

This helps distinguish between information that is merely reworded and information whose meaning has actually changed.

---

## 4. Knowledge Drift Score

DriftLens calculates an overall percentage representing the proportion of information that changed between the two documents.

```text
Knowledge Drift Score

██████████████░░░░░░

67%
```

The score considers:

```text
NEW
+
CHANGED
+
REMOVED
```

relative to the total detected claims.

---

## 5. Impact Analysis

Not every change has the same importance.

DriftLens evaluates detected changes and assigns:

```text
HIGH
MEDIUM
LOW
```

For example:

```text
API version changed
→ HIGH

Documentation wording changed
→ LOW

New feature introduced
→ MEDIUM
```

---

## 6. Interactive Visualizations

The system generates interactive visualizations using Plotly.

### Drift Score

```text
Knowledge Drift
      ↓
    67%
```

### Category Distribution

```text
NEW          ███████
CHANGED      ████████████
REMOVED      ███
UNCHANGED    █████████████████████
```

### Impact Distribution

```text
HIGH
MEDIUM
LOW
```

---

## 7. Knowledge Change Graph

DriftLens creates a graph connecting previous and updated claims.

```text
OLD CLAIM
    │
    ▼
CHANGED
    │
    ▼
NEW CLAIM
```

For larger documents:

```text
                OLD CLAIM A
                     │
                  CHANGED
                     │
                NEW CLAIM A
                     │
                     │
                OLD CLAIM B
                     │
                  REMOVED
                     
                NEW CLAIM C
                     │
                    NEW
```

This provides a structural view of how knowledge evolved.

---

## 8. PDF and TXT Support

DriftLens supports:

```text
.pdf
.txt
```

PDF text is extracted automatically before analysis.

---

# System Architecture

```text
                    ┌─────────────────────┐
                    │      OLD DOCUMENT   │
                    └──────────┬──────────┘
                               │
                               ▼
                       Text Extraction
                               │
                               │
                    ┌──────────┴──────────┐
                    │                     │
                    ▼                     ▼
              Claim Extraction     Claim Extraction
                    │                     │
                    ▼                     ▼
             Hugging Face           Hugging Face
              Embeddings             Embeddings
                    │                     │
                    └──────────┬──────────┘
                               ▼
                       Semantic Matching
                               │
                               ▼
                   Hugging Face NLI Model
                               │
                               ▼
                     Claim Relationship
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
             NEW            CHANGED          REMOVED
              │                │                │
              └────────────────┼────────────────┘
                               │
                               ▼
                         Impact Analysis
                               │
                               ▼
                      Knowledge Drift Score
                               │
                 ┌─────────────┴─────────────┐
                 ▼                           ▼
          Interactive Charts          Knowledge Graph
                 │                           │
                 └─────────────┬─────────────┘
                               ▼
                         Gradio Interface
```

---

# Technology Stack

### Machine Learning

* Hugging Face Transformers
* PyTorch
* DistilBERT
* BART-MNLI

### NLP

* Transformer embeddings
* Semantic similarity
* Natural Language Inference
* Claim-level comparison

### Document Processing

* PyMuPDF

### Visualization

* Plotly
* NetworkX

### Interface

* Gradio

### Data Processing

* NumPy
* Pandas
* Scikit-learn

---

# Hugging Face Models

DriftLens uses the following Hugging Face models.

### Embedding Model

```text
distilbert-base-uncased
```

Used to generate contextual representations for semantic comparison.

### NLI Model

```text
facebook/bart-large-mnli
```

Used to analyze relationships between claims.

---

# Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/DriftLens.git
cd DriftLens
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Or install directly:

```bash
pip install transformers accelerate pymupdf gradio plotly networkx scikit-learn pandas
```

---

# Running the Project

Run:

```bash
python app.py
```

Or run the complete notebook in Google Colab.

The application launches a Gradio interface.

```text
OLD DOCUMENT
     +
NEW DOCUMENT
     ↓
ANALYZE KNOWLEDGE DRIFT
     ↓
DRIFTLENS REPORT
```

---

# Google Colab

The project can be executed directly in Google Colab.

Recommended configuration:

```text
Runtime
   ↓
Change runtime type
   ↓
GPU
```

A GPU can significantly improve Transformer inference speed.

---

# Example Workflow

### Step 1

Upload the previous document:

```text
old_document.pdf
```

### Step 2

Upload the updated document:

```text
new_document.pdf
```

### Step 3

Click:

```text
ANALYZE KNOWLEDGE DRIFT
```

### Step 4

DriftLens extracts claims from both documents.

### Step 5

Hugging Face models perform semantic analysis.

### Step 6

The system produces:

```text
Drift Score
Change Categories
Impact Analysis
Detected Claims
Knowledge Graph
CSV Report
```

---

# Example Output

```text
DRIFTLENS REPORT

Knowledge Drift Score
67%

NEW
8

CHANGED
12

REMOVED
4

UNCHANGED
31
```

Example detected change:

```text
OLD:
The API uses version 1.

NEW:
The API uses version 3.

TYPE:
CHANGED

IMPACT:
HIGH

RELATION:
CONTRADICTION
```

---

# Output Report

DriftLens automatically generates:

```text
driftlens_report.csv
```

The report contains:

```text
Type
Old Claim
New Claim
Similarity
NLI
Confidence
Impact
```

This makes the analysis easy to export and inspect.

---

# Project Structure

```text
DriftLens/
│
├── app.py
├── requirements.txt
├── README.md
│
├── examples/
│   ├── old_document.pdf
│   └── new_document.pdf
│
└── outputs/
    └── driftlens_report.csv
```

If using the complete Colab implementation, the entire application can also be contained in a single notebook cell.

---

# Why DriftLens?

Most document comparison tools focus on:

```text
What words changed?
```

DriftLens focuses on:

```text
What knowledge changed?
```

This distinction makes it useful for evolving:

* Technical documentation
* Product specifications
* Research documents
* Policies
* API documentation
* Internal knowledge bases
* Reports
* Requirements documents
* Versioned documentation

---

# Limitations

DriftLens is an experimental NLP system and should not be treated as an authoritative source of truth.

Potential limitations include:

* Long documents may require chunking.
* Semantic similarity can produce false matches.
* NLI models can occasionally misinterpret complex claims.
* Impact classification currently uses a hybrid rule-based approach.
* Numerical reasoning is not guaranteed to be correct.
* Tables and images inside PDFs may not be fully represented by extracted text.

For high-stakes applications, detected changes should be manually verified.

---

# Future Improvements

Potential extensions include:

```text
Multimodal document analysis
        ↓
Tables + Images + Text
```

```text
Knowledge version timeline
        ↓
v1 → v2 → v3 → v4
```

```text
LLM-based impact reasoning
        ↓
Why does this change matter?
```

```text
Vector database
        ↓
Search across thousands of documents
```

```text
LoRA fine-tuning
        ↓
Domain-specific drift detection
```

```text
Automated monitoring
        ↓
Detect knowledge drift continuously
```

---

# Research Direction

A future version could investigate a dedicated metric for measuring information change:

## Knowledge Drift Index

```text
KDI =
Weighted Changed Information
─────────────────────────────
Total Relevant Information
```

The weighting could incorporate:

```text
Semantic Difference
+
Confidence
+
Impact
+
Information Importance
```

This could turn DriftLens from an application into an experimental framework for studying **knowledge evolution in document collections**.

---

# Performance Considerations

The current implementation performs claim-level pairwise semantic comparison.

For very large documents, computational cost can increase.

Possible optimizations include:

* FAISS
* Approximate nearest-neighbor search
* Batched inference
* GPU acceleration
* Smaller embedding models
* Vector databases
* Claim deduplication
* Hierarchical document retrieval

---

# Responsible AI

DriftLens should be used as an **analysis and decision-support tool**, not as an unquestionable authority.

A detected contradiction or change represents a model-generated interpretation and should be reviewed against the original source documents.

---

# License

This project is intended for educational, research, and portfolio purposes.

Add your preferred open-source license before publishing the repository.

---

# Author

**Your Name**

AI / Machine Learning / NLP Project

---

## Project Tagline

> **DriftLens — Because documents change. Knowledge drifts.**

## Topics

```text
huggingface
transformers
llm
nlp
deep-learning
machine-learning
document-ai
semantic-search
natural-language-inference
pytorch
gradio
plotly
knowledge-graph
information-retrieval
ai
```
