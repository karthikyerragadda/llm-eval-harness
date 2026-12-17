# LLM Evaluation Harness

![Python](https://img.shields.io/badge/Python-3.10+-8B6F47?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-A0826D?logo=streamlit&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-Haiku%204.5-D4A373)
![License](https://img.shields.io/badge/license-MIT-6B5B4B)

A small framework for measuring how well an LLM answers questions about a legal contract. It runs a fixed test set through Claude, scores every answer three different ways, and shows the results in an interactive Streamlit dashboard.

## Scoring methods

| Method | What it checks | Output |
|---|---|---|
| **Exact match** | Does the expected answer appear in the response? | pass / fail |
| **Keyword coverage** | What share of the expected keywords appear? | 0–100 % |
| **LLM-as-judge** | A second Claude call grades the answer against the expected answer | 0–10 |

Using three methods side by side shows where they disagree: exact match is strict and misses paraphrases, keyword coverage is lenient, and the judge sits in between.

## Features

- 10 legal Q&A test cases with expected answers and keywords (`dataset.py`)
- Scoring functions in plain, testable Python (`evaluator.py`)
- Dashboard with overall metrics, charts and a per-question pass/fail breakdown (`app.py`)

## Quick start

```bash
git clone https://github.com/karthikyerragadda/llm-eval-harness.git
cd llm-eval-harness
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # then add your ANTHROPIC_API_KEY
streamlit run app.py
```

## Limitations and next steps

- **Self-grading:** the judge is the same model that wrote the answer, which can inflate scores. A different judge model, or a human-labelled calibration set, would make the judge score more trustworthy.
- 10 test cases are enough to demo the method, not to draw strong conclusions.
- Each run calls the API live; caching responses would make runs repeatable and cheaper.

## License

MIT
