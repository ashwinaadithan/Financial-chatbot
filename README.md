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
| V1 | `financial_chatbot_v1.ipynb` | Context injection |
| V2 | `financial_chatbot_v2.ipynb` | RAG with BM25 retrieval |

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

## V2: RAG with BM25 Retrieval

**Architecture:**
```
Query --> Query Expansion --> BM25 Search --> Top-K Chunks --> LLM --> Validation --> Response
```

**How it works:**
1. Convert data rows to text chunks with keyword-enriched search text
2. Index chunks using BM25 (Okapi)
3. Expand user query with domain-specific synonyms
4. Retrieve top-K relevant chunks
5. Generate response with LLM using few-shot prompt
6. Validate response contains only numbers from context
7. Reject hallucinated responses

**Improvements over V1:**

| Aspect | V1 | V2 |
|--------|----|-----|
| Search | None | BM25 with query expansion |
| Matching | Exact keywords | Keywords + synonyms |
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
PERPLEXITY_API_KEY=your_api_key_here
```
4. Run notebook cells in order

## Files

```
Financial-chatbot/
├── financial_chatbot_v1.ipynb   # Simple approach
├── financial_chatbot_v2.ipynb   # RAG approach
├── holdings.csv                  # Fund holdings data
├── trades.csv                    # Trade transactions
├── requirements.txt              # Dependencies
├── .env                          # API key (not in repo)
├── .env.example                  # Template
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

Q: What is the weather?
A: Sorry can not find the answer
```

## Tech Stack

| Component | V1 | V2 |
|-----------|----|-----|
| LLM | Perplexity (sonar) | Perplexity (sonar) |
| Search | - | BM25 (rank_bm25) |
| Query Processing | - | Synonym expansion |
| Validation | - | Number grounding |
