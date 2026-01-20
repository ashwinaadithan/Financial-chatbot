# Financial Data Chatbot

A chatbot that answers questions from financial CSV files using LLM with strict hallucination prevention.

## Problem Statement

Build a chatbot that:
- Answers questions only from `holdings.csv` and `trades.csv`
- Returns "Sorry can not find the answer" when data is unavailable
- Never hallucinates

## Versions

| Version | File | Approach |
|---------|------|----------|
| V1 | `financial_chatbot.ipynb` | Context injection |
| V2 | `financial_chatbot_v2.ipynb` | Hybrid RAG (BM25 + Semantic) |

---

## V1: Context Injection

**Architecture:**
```
Query --> Aggregate Data --> Inject into Prompt --> LLM --> Response
```

**How it works:**
1. Load CSV files into pandas DataFrames
2. Aggregate summaries (holdings count, trades count, P&L ranking)
3. Inject entire summary into LLM system prompt
4. LLM answers from the provided context

**Pros:**
- Simple and fast
- Works well for small datasets

**Cons:**
- Does not scale to large files
- No semantic understanding of queries

---

## V2: Hybrid RAG (BM25 + Semantic)

**Architecture:**
```
Query ──┬──> BM25 (sparse) ──────┬──> RRF Fusion --> Top-K --> LLM --> Validation --> Response
        └──> Embeddings (dense) ─┘
```

**How it works:**
1. Convert data rows to text chunks with keyword-rich search text and semantic descriptions
2. Index chunks using BM25 (sparse) and Jina Embeddings (dense)
3. Query both indices and combine results using Reciprocal Rank Fusion
4. Retrieve top-K relevant chunks
5. Generate response with LLM using few-shot prompt
6. Validate response contains only numbers from context
7. Reject hallucinated responses

**Improvements over V1:**

| Aspect | V1 | V2 |
|--------|----|----|
| Search | None | Hybrid (BM25 + Semantic) |
| Matching | Exact keywords | Keywords + meaning |
| Synonyms | None | Embedded understanding |
| Comparisons | Limited | Semantic comparison chunks |
| Validation | None | Number grounding check |
| Scalability | Limited | Handles large files |

---

## Setup

1. Clone repository
2. Install dependencies:
```bash
pip install -r requirements.txt
```
3. Create `.env` file:
```
PERPLEXITY_API_KEY=your_perplexity_key

# Optional: enables hybrid search
JINA_API_KEY=your_jina_key
```

Get free Jina API key at: https://jina.ai/embeddings (1M tokens/month free)

4. Run notebook cells in order

## Files

```
Financial-chatbot/
├── financial_chatbot.ipynb       # V1: Simple approach
├── financial_chatbot_v2.ipynb    # V2: Hybrid RAG
├── holdings.csv                   # Fund holdings data
├── trades.csv                     # Trade transactions
├── requirements.txt               # Dependencies
├── .env                           # API keys (not in repo)
├── .env.example                   # Template
├── .gitignore
└── README.md
```

## Data

| File | Rows | Description |
|------|------|-------------|
| `holdings.csv` | 1,022 | Fund holdings with P&L metrics |
| `trades.csv` | 649 | Trade transactions |

## Example Queries

```
Q: How many holdings does Garfield have?
A: Garfield has 221 holdings.

Q: Total trades for UNC Investment Fund?
A: UNC Investment Fund has 142 trades.

Q: Which fund performed best?
A: Ytum performed best with YTD P&L of +$7,229,903.10.

Q: Compare the performance of Garfield and Heather
A: Garfield has 221 holdings with -$168,551,028.29 YTD P&L.
   Heather has 195 holdings with -$181,597,104.70 YTD P&L.
   Garfield is performing better.

Q: Are there any profitable funds?
A: Profitable funds: Ytum (+$7,229,903.10), NPSMF1 (+$304,338.65), 
   NPSMF2 (+$297,590.20), NPSMF3 (+$207,308.09), AIV 1 (+$21,051.59)

Q: What is the weather?
A: Sorry can not find the answer
```

## Tech Stack

| Component | V1 | V2 |
|-----------|----|----|
| LLM | Perplexity (sonar) | Perplexity (sonar) |
| Sparse Search | - | BM25 (rank_bm25) |
| Dense Search | - | Jina Embeddings API |
| Fusion | - | Reciprocal Rank Fusion |
| Validation | - | Number grounding |

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     HYBRID RAG PIPELINE                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Query ──┬──> BM25 Index ────────────┬──> RRF Fusion        │
│          │   (keyword matching)       │        │            │
│          │                            │        ▼            │
│          └──> Jina Embeddings ────────┘   Top-K Chunks      │
│              (semantic similarity)             │            │
│                                                ▼            │
│                                         LLM Generation      │
│                                                │            │
│                                                ▼            │
│                                          Validation         │
│                                                │            │
│                                                ▼            │
│                                            Response         │
└─────────────────────────────────────────────────────────────┘
```
