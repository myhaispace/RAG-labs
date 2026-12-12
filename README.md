# RAG in Practice — labs

Hands-on notebooks for the course **RAG in Practice: from yesterday's patches to today's design**
(College of Computing, UM6P).

> ⚠️ **All documents in this repository are fictional.** Suppliers X, Y, Z, W, V, contracts S-14, S-15, S-41
> and every figure are invented for training. Never paste real company documents into Colab or an external API.

## Get started

**Option 1 — Colab (recommended).** Click the badge, then *File → Save a copy in Drive*.

| Lab | Topic | Notebook | Handout |
|---|---|---|---|
| 1 | Build a basic RAG, then watch it fail | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/myhaispace/RAG-labs/blob/main/lab1/lab1_basic_rag.ipynb) | [PDF](lab1/lab1_handout.pdf) |
| 2 | *coming soon* | | |
| 3 | *coming soon* | | |

**Option 2 — clone.**

```bash
git clone https://github.com/myhaispace/RAG-labs.git
cd RAG-labs
pip install sentence-transformers scikit-learn pandas anthropic
jupyter notebook lab1/lab1_basic_rag.ipynb
```

## Choosing a generator

Each notebook has a `GEN_BACKEND` switch in its first cell:

- `"claude"` — hosted model through the Anthropic API. In Colab, add your key under **Secrets** as `ANTHROPIC_API_KEY`; locally, set the environment variable.
- `"local"` — a small open-weight model (Qwen2.5-1.5B-Instruct). Use a GPU runtime.
- `"none"` — no model; prints the prompt that would be sent.

## Repository layout

```
lab1/
  lab1_basic_rag.ipynb   # the notebook (the corpus is embedded, no download needed)
  lab1_handout.pdf       # instructions and observation sheet
  corpus/                # the same fictional documents, readable on GitHub
```
