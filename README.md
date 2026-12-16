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
| 2 | Break it, then fix it: six failure scenarios, hybrid search, a reranker | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/myhaispace/RAG-labs/blob/main/lab2/lab2_break_and_fix.ipynb) | [PDF](lab2/lab2_handout.pdf) |
| 3 | Evaluate before you believe: golden set, metrics, LLM judge, A/B decision | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/myhaispace/RAG-labs/blob/main/lab3/lab3_evaluate.ipynb) | [PDF](lab3/lab3_handout.pdf) |

**Option 2 — clone.**

```bash
git clone https://github.com/myhaispace/RAG-labs.git
cd RAG-labs
pip install sentence-transformers scikit-learn pandas anthropic rank_bm25 pypdf
jupyter notebook lab1/lab1_basic_rag.ipynb
```

## Choosing a generator

Each notebook has a `GEN_BACKEND` switch in its first cell:

- `"claude"` — hosted model through the Anthropic API. In Colab, click the 🔑 icon (**Secrets**) in the left bar, add `ANTHROPIC_API_KEY` with your key and switch on **Notebook access**; the notebook reads it with `google.colab.userdata.get` and passes it straight to the client, without printing it or copying it into `os.environ`. Locally, set the `ANTHROPIC_API_KEY` environment variable (or type the key at the hidden prompt). Never paste a key into a cell: a saved or shared notebook keeps it. The setup cell, and every model call (at most once a minute), scans the notebook for anything that looks like an Anthropic key and stops with a warning, without showing the key. Answers use Claude Haiku 5.5 (fast, low cost); in Lab 3 the judge and the agent use Claude Sonnet 5.5. Each answer prints its tokens, seconds and estimated cost.
- `"local"` — an open-weight model running in Colab (T4 GPU runtime). `LOCAL_MODEL` picks the size: Qwen2.5-1.5B-Instruct (default, fast) or Qwen2.5-7B-Instruct (better answers, loaded in 4-bit, 10–30 s per answer). In Lab 3, `JUDGE_BACKEND` can use a different model for the judge than for the answers.
- `"none"` — no model; prints the prompt that would be sent.

## Repository layout

```
lab1/
  lab1_basic_rag.ipynb   # the notebook (the corpus is embedded, no download needed)
  lab1_handout.pdf       # instructions and observation sheet
  corpus/                # the same fictional documents, readable on GitHub
lab2/
  lab2_break_and_fix.ipynb
  lab2_handout.pdf
  corpus/                # Lab 1 corpus + a draft amendment and a scanned PDF
lab3/
  lab3_evaluate.ipynb
  lab3_handout.pdf
  corpus/                # Lab 2 corpus + a fictional ERP extract (CSV)
```
