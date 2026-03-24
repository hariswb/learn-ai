# ML Engineer Transition Plan
### Focus: Classical/Applied NLP → Document Processing (Legal Tech & Fintech)

---

## Overview

| | |
|---|---|
| **Background** | 6 years SWE, Python & JavaScript, ETL pipelines |
| **Target Role** | ML Engineer — NLP / Document Processing |
| **Industries** | Legal Tech, Fintech |
| **Duration** | 3 months |
| **Key Stack** | spaCy, HuggingFace, LayoutLM, FastAPI, Elasticsearch |

---

## Month 1 — Foundations & Core NLP

### Week 1 — Text Processing Fundamentals

**Topics:** spaCy, entity extraction, vector spaces

**Exercise:**
Process 50 financial news headlines with spaCy — extract all `ORG`, `MONEY`, `DATE` entities, visualize with `displacy`

**Math Exercise:**
Represent 3 words as vectors manually, compute distance between them in a 2D plot with matplotlib

**Deliverable:**
Jupyter notebook — entity extraction report on financial headlines with visualizations

**Resources:**
- spaCy official docs: [spacy.io/usage](https://spacy.io/usage)
- 3Blue1Brown: Essence of Linear Algebra — Chapter 1-2

---

### Week 2 — Document Parsing

**Topics:** PyMuPDF, pdfplumber, Unstructured.io, matrix multiplication

**Exercise:**
Download 5 SEC EDGAR 10-K filings, extract text + metadata (pages, sections, headers) with pdfplumber

**Math Exercise:**
Multiply two small matrices by hand then verify with NumPy — map this to "how a sentence becomes a matrix"

**Deliverable:**
Python module `doc_parser.py` — accepts a PDF path, returns structured JSON with text, metadata, and sections

**Resources:**
- SEC EDGAR: [sec.gov/cgi-bin/browse-edgar](https://sec.gov/cgi-bin/browse-edgar)
- 3Blue1Brown: Essence of Linear Algebra — Chapter 3-4

---

### Week 3 — Classical ML for Text

**Topics:** TF-IDF, text classification, scikit-learn, probability & Bayes theorem

**Exercise:**
Build a TF-IDF + logistic regression classifier to distinguish invoices vs contracts vs filings using scikit-learn

**Math Exercise:**
Compute Bayes theorem by hand on a small example — *"given the word 'payment', what's the probability this is an invoice?"*

**Deliverable:**
Trained classifier + evaluation report (precision, recall, F1 per class) in a notebook

**Resources:**
- StatQuest: Probability series
- scikit-learn docs: text feature extraction

---

### Week 4 — Embeddings

**Topics:** Sentence transformers, nearest-neighbor search, dot product & cosine similarity

**Exercise:**
Embed 20 SEC filing paragraphs with `sentence-transformers`, build a simple nearest-neighbor search, query it with plain English questions

**Math Exercise:**
Compute cosine similarity by hand between two vectors, verify with sklearn

**Deliverable:**
`similarity_search.py` — CLI tool that accepts a query string, returns top 3 most similar paragraphs from your corpus

**Resources:**
- HuggingFace sentence-transformers docs
- 3Blue1Brown: Essence of Linear Algebra — Chapter 5

---

## Month 2 — Transformers & Document AI

### Week 5 — HuggingFace Fundamentals

**Topics:** Fine-tuning BERT, pipelines, tokenizers, cross-entropy loss

**Exercise:**
Fine-tune `bert-base-uncased` on FinancialPhraseBank for sentiment classification (positive/negative/neutral)

**Math Exercise:**
Compute cross-entropy loss by hand for 3 predictions, compare to `torch.nn.CrossEntropyLoss` output

**Deliverable:**
Fine-tuned model pushed to HuggingFace Hub + model card documenting dataset, metrics, and limitations

**Resources:**
- HuggingFace NLP Course: [huggingface.co/learn/nlp-course](https://huggingface.co/learn/nlp-course)
- Dataset: FinancialPhraseBank
- StatQuest: Cross Entropy

---

### Week 6 — NER with Transformers

**Topics:** BERT token classification, seqeval, gradient descent & chain rule

**Exercise:**
Fine-tune `bert-base-uncased` for NER on a small manually labeled set of SEC sentences — label `ORG`, `MONEY`, `DATE`, `PERCENT`

**Math Exercise:**
Draw the gradient descent path on a simple 2D loss surface, identify local vs global minima

**Deliverable:**
NER model + evaluation notebook with seqeval metrics (per-entity precision, recall, F1)

**Resources:**
- HuggingFace token classification guide
- 3Blue1Brown: Neural Networks series — Chapter 1-3

---

### Week 7 — LayoutLM

**Topics:** LayoutLMv3, form field extraction, softmax

**Exercise:**
Run LayoutLMv3 on 10 invoice PDFs — extract vendor name, date, total amount, line items

**Math Exercise:**
Compute softmax by hand on 4 logits, observe how temperature scaling changes the distribution

**Deliverable:**
`invoice_extractor.py` — accepts invoice PDF, returns structured JSON with extracted fields and confidence scores

**Resources:**
- HuggingFace LayoutLM docs
- Microsoft LayoutLM research page

---

### Week 8 — OCR Integration

**Topics:** Tesseract, AWS Textract, scanned PDF pipelines, precision/recall math

**Exercise:**
Take 10 scanned PDFs, run Tesseract vs AWS Textract, compare output quality, feed results into your NER pipeline from Week 6

**Math Exercise:**
Build a confusion matrix by hand from 20 NER predictions, derive precision and recall manually

**Deliverable:**
End-to-end script `ocr_ner_pipeline.py` — scanned PDF in, structured entity JSON out, with a quality score per document

**Resources:**
- Tesseract docs
- AWS Textract developer guide

---

## Month 3 — Production & Portfolio

### Week 9 — Storage & Search

**Topics:** Elasticsearch, pgvector, hybrid search, TF-IDF math

**Exercise:**
Index your SEC filings into Elasticsearch (BM25) and pgvector (semantic), run 10 queries against both, compare result quality

**Math Exercise:**
Derive TF-IDF score by hand for 2 terms across 3 documents, verify with sklearn's `TfidfVectorizer`

**Deliverable:**
`document_store.py` — module with `ingest()` and `search()` functions supporting both BM25 and semantic search with a `mode` parameter

**Resources:**
- Elasticsearch Python client docs
- pgvector GitHub repo

---

### Week 10 — Serving & APIs

**Topics:** FastAPI, MLflow model versioning, PCA

**Exercise:**
Wrap your Week 8 pipeline in a FastAPI endpoint, log model metrics and artifacts to MLflow, version your NER model

**Math Exercise:**
Run PCA on your document embeddings from Week 4, plot the first 2 components, observe clustering by document type

**Deliverable:**
Running FastAPI service with `/extract` endpoint — accepts PDF upload, returns JSON. MLflow experiment with at least 3 logged runs

**Resources:**
- FastAPI docs
- MLflow quickstart guide
- StatQuest: PCA

---

### Week 11 — Capstone Build

**Topics:** Full system integration

**Exercise:**
Wire everything together — EDGAR ingestion → OCR → parsing → NER → storage → API

**Deliverable:**
Working system end-to-end, all components integrated, README with architecture diagram

---

### Week 12 — Capstone Polish

**Topics:** Evaluation, failure analysis, math review

**Exercise:**
Write evaluation harness — run 50 filings through the pipeline, measure extraction quality, identify failure cases

**Math Exercise:**
Review — revisit the 2 math concepts that felt weakest with a fresh exercise

**Deliverable:**
GitHub repo with:
- Clean, documented modules
- Demo notebook
- 1-page PDF summarizing extraction quality metrics

---

## Capstone Project: SEC EDGAR Document Intelligence Pipeline

```
SEC EDGAR 10-K Filings
        ↓
   PDF Ingestion
  (pdfplumber / PyMuPDF)
        ↓
   OCR if scanned
  (Tesseract / Textract)
        ↓
   NER Extraction
  (fine-tuned BERT / LayoutLM)
  ORG · MONEY · DATE · PERCENT
        ↓
   Document Store
  (Elasticsearch BM25 + pgvector)
        ↓
   FastAPI /extract endpoint
  → Structured JSON output
```

---

## Full Stack Reference

| Layer | Tools |
|---|---|
| Parsing | PyMuPDF, pdfplumber, Unstructured.io |
| NLP core | spaCy, HuggingFace Transformers |
| IE / NER | fine-tuned BERT, LayoutLMv3 |
| OCR | Tesseract, AWS Textract |
| Storage / Search | Elasticsearch, pgvector |
| Serving | FastAPI |
| Experiment tracking | MLflow |
| Math | 3Blue1Brown, StatQuest |

---

## Math Integration Summary

| Week | Math Topic | Resource |
|---|---|---|
| 1 | Vectors & vector spaces | 3B1B Ch. 1-2 |
| 2 | Matrix multiplication | 3B1B Ch. 3-4 |
| 3 | Probability & Bayes theorem | StatQuest: Probability |
| 4 | Dot product & cosine similarity | 3B1B Ch. 5 |
| 5 | Cross-entropy loss | StatQuest: Cross Entropy |
| 6 | Gradient descent & chain rule | 3B1B Neural Networks Ch. 1-3 |
| 7 | Softmax & temperature scaling | StatQuest: Softmax |
| 8 | Confusion matrix, precision, recall | Derive by hand |
| 9 | TF-IDF derivation | sklearn verification |
| 10 | PCA & dimensionality reduction | StatQuest: PCA |
| 12 | Review weakest concepts | — |

> **Rule:** 3-4 hours math per week. Never let it crowd out building. Learn it when the code forces you to care.

---

## Definition of Done (Every Week)

- [ ] Code committed to GitHub
- [ ] Deliverable runs without errors on a fresh clone
- [ ] You can explain every line and the math behind it

---

## Target Industries

| Industry | Key Tasks | Differentiator |
|---|---|---|
| **Fintech** | Invoice extraction, financial NER, table parsing, SEC filings | Public datasets (EDGAR), high volume, LayoutLM |
| **Legal Tech** | Clause extraction, contract review, obligation detection | Domain models (LegalBERT), small labeled datasets, explainability |

---

*Start with fintech (public data, easier portfolio) → layer in legal tech during interviews*
