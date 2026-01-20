# Financial Data Chatbot

A chatbot trained on financial holdings and trades data using LLM with RAG architecture.

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Create environment file:
```bash
cp .env.example .env
```

3. Add your Perplexity API key to `.env`

4. Run the notebook:
```bash
jupyter notebook financial_chatbot.ipynb
```

## Files

| File | Description |
|------|-------------|
| `financial_chatbot.ipynb` | Main chatbot notebook |
| `holdings.csv` | Fund holdings data |
| `trades.csv` | Trade transactions data |
| `.env.example` | Environment template |
| `requirements.txt` | Python dependencies |

## Architecture

```
User Query → Data Context → LLM (Perplexity) → Response
```

The chatbot uses context injection to ground the LLM on the provided data files only. If a question cannot be answered from the data, it returns a fallback message.

## Example Queries

- "How many holdings does Garfield have?"
- "Total number of trades for UNC Investment Fund"
- "Which funds performed better based on yearly profit and loss?"
