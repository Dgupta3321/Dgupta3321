## Hi, I'm Dhruv 👋

I work on evaluating search and LLM systems: checking whether the number on the leaderboard is real, or an artefact of the judge, the translation or the pipeline.

MSc Data Science, University of Glasgow (degree January 2027) · previously software test engineering in warehouse robotics

### What I'm working on

- **MSc dissertation** (supervised by Dr Sean MacAvaney): *Same Answer, Different Verdict: Evaluating Responses and Reliability of LLM Judges in Multilingual Agentic Search*, on MAST (FIRE 2026), six languages, 300 agent answers.
  - Three open LLM judges agree on 294 of 300 answers (pairwise Cohen's κ 0.965–0.986), yet on controlled answers with known verdicts each accepts about half of the correct answers that carry a false extra detail: **agreement hides a shared blind spot**.
  - A checklist-based LLM translation rater agrees with my human ratings of the Hindi queries (κ = 0.72). Lost answers in other languages track a collapse in **evidence recall (0.78 → 0.22)**, not translation quality or judge language.
  - The pipeline around the judge adds unreported error: broken agent runs and a verdict parser that misreads bold text.
- **Reproducing IR baselines** with [Anserini](https://github.com/castorini/anserini) and [Pyserini](https://github.com/castorini/pyserini): BM25 on MS MARCO passage, MRR@10 = 0.1874, Recall@1000 = 0.8573.

### Projects

- [stocknet-prediction](https://github.com/Dgupta3321/stocknet-prediction): next-day stock movement on the StockNet benchmark with BiLSTM/GRU + temporal attention. Strict chronological split, and MCC instead of accuracy, because the do-nothing baseline wins on F1.

### Tools

Python · PyTorch · pandas · scikit-learn · SciPy/statsmodels · SQL · Hugging Face · Java (Anserini/Lucene) · Git · Linux · Power BI

### Open to

Funded **PhD positions** in IR / NLP evaluation, and **data science, AI engineering and LLM evaluation** roles from February 2027.

📍 Glasgow → New Delhi (January 2027) · 📫 dhruv3321gupta@gmail.com · [LinkedIn](https://www.linkedin.com/in/dhruv-gupta-ds)
