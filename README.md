## Hi, I'm Dhruv 👋

I build and evaluate **search and LLM systems**, and I care about one question: *when a system says it's right, can we trust that?*

MSc Data Science, University of Glasgow (degree January 2027) · previously software test engineering in warehouse robotics

### Highlights

- 🔎 **Open-source contributor to [Anserini](https://github.com/castorini/anserini) and [Pyserini](https://github.com/castorini/pyserini)** (University of Waterloo): completed the Castorini "Foundations of Retrieval" onboarding, reproducing BM25, dense (BGE) and learned-sparse (SPLADE-v3) retrieval exactly. Merged PRs: [anserini#3605](https://github.com/castorini/anserini/pull/3605) · [pyserini#2881](https://github.com/castorini/pyserini/pull/2881)
- 🧪 **MSc dissertation** (supervised by Dr Sean MacAvaney): *Same Answer, Different Verdict: Evaluating Responses and Reliability of LLM Judges in Multilingual Agentic Search* (MAST, FIRE 2026; six languages, 300 agent answers)
  - Three open LLM judges agree on 294 of 300 answers, yet on 408 known-answer cases each accepts about half of the correct answers that carry a false extra detail: **agreement hides a shared blind spot**.
  - 24% of agent runs were silently mis-scored by the pipeline; I built an automated detect, re-run and audit fix that recovered 68 of 73.
  - Lost answers in other languages track a collapse in **evidence recall (0.78 → 0.22)**, not translation quality.
- 🏆 **JPMorganChase Data for Good Hackathon** (Glasgow, Oct 2026): Honourable Mention, reproducible pandas pipeline linking 16 months of charity data (576 of 577 records matched).

### Projects

| Project | What it shows |
|---|---|
| [rag-eval-lab](https://github.com/Dgupta3321/rag-eval-lab) | RAG claim verification on SciFact with a local tool-calling agent (LangGraph + Qwen 2.5 7B). Baselines reproduced exactly and significance-tested (hybrid gain p = 0.92). On 300 held-out claims: 0.57 macro-F1 vs a 0.41 baseline, gold abstract retrieved 94% of the time, so errors come from reasoning and output format, not search |

| [stocknet-prediction](https://github.com/Dgupta3321/stocknet-prediction) | BiLSTM/GRU + temporal attention on StockNet; strict chronological split, MCC instead of accuracy because the do-nothing baseline wins on F1 |

### Tools

Python · PyTorch · pandas · scikit-learn · SciPy / statsmodels · SQL (BigQuery) · Hugging Face · vLLM / Ollama · Pyserini / Faiss · Java (Anserini / Lucene) · Docker · Git · Linux · Power BI

### Open to

**Data science, AI engineering and LLM evaluation roles** (UK, Europe, India) from February 2027, and **funded PhD positions** in IR / NLP evaluation.

📫 dhruv3321gupta@gmail.com · [LinkedIn](https://www.linkedin.com/in/dhruv-gupta-ds)
