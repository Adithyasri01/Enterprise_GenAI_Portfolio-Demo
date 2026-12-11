# Enterprise GenAI Engineering Portfolio

**Author:** Adithya Kumar Sridhar  
**Version:** 1.0 — local functional baseline  
**Environment:** Google Colab / Jupyter Notebook / Python

## Overview

Five independent Python prototypes demonstrate retrieval, model routing, controlled agent workflows, conversational analytics and AI evaluation using synthetic data. The master notebook provides a common demonstration interface and reproducible evaluation workflow. No paid API key or GPU is required.

## Projects

| Repository | Implementation |
|---|---|
| Enterprise-Hybrid-RAG | Lexical and character n-gram retrieval, reciprocal rank fusion, overlap re-ranking and extractive answers |
| Intelligent-LLM-Gateway | Simulated provider routing, fallback, in-memory caching and request budgets |
| Secure-Agentic-AI | Deterministic tool routing, deny rules and approval gates for simulated actions |
| Conversational-SQL-Analyst | Natural-language mapping to allowlisted SQL templates, read-only SQLite and tabular results |
| LLM-Evaluation-Harness | Exact-match regression tests, manually labelled safety cases and latency measurement |

## Architecture

```mermaid
flowchart TD
    U[User] --> N[Colab or Jupyter notebook]
    N --> W[Interactive ipywidgets interface]
    W --> R[Hybrid retrieval]
    W --> G[Simulated LLM gateway]
    W --> A[Controlled agent]
    W --> S[Text-to-SQL]
    W --> E[Evaluation harness]
    D[Synthetic data] --> R
    D --> S
    D --> E
    N --> T[Run individual evaluation scripts]
    T --> M[Metrics JSON and CSV]
    M --> P[Evaluation chart]
```

The notebook dispatches to independent modules; this is not an integrated production agent pipeline.

## Repository structure

```text
README.md
requirements.txt
Enterprise_GenAI_Colab_Jupyter(1).ipynb
Enterprise_GenAI_Portfolio.zip
genai_portfolio/                  # Extracted by the notebook
    Enterprise-Hybrid-RAG/
    Intelligent-LLM-Gateway/
    Secure-Agentic-AI/
    Conversational-SQL-Analyst/
    LLM-Evaluation-Harness/
```

Each project includes `core.py`, `app.py`, `demo.ipynb`, `data.json`, `evaluate.py`, `metrics.json`, `architecture.mmd`, `README.md`, `requirements.txt` and `.gitignore`.

## Google Colab

1. Open https://colab.research.google.com/ and upload the master `.ipynb` notebook.
2. Select **Runtime > Run all**.
3. Upload `Enterprise_GenAI_Portfolio.zip` when prompted. The notebook extracts the archive and installs its core dependencies.
4. Run the individual demonstrations or use the interactive project selector. Change the input and click **Run**. For the agent, approval only authorises a simulated action.
5. Download the evaluation CSV, chart and updated archive from the Colab Files panel before ending the session.

## Local Jupyter

Keep the notebook, companion ZIP and requirements file in the same directory. From a terminal in that directory:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Open the master notebook and run all cells. No VS Code is required. If installing into an existing notebook environment, use `%pip install -r requirements.txt` in a cell.

## Example inputs

| Project | Example |
|---|---|
| Hybrid RAG | damaged items refund |
| LLM Gateway | Explain insurance claims |
| AI Agent | refund (with or without simulated approval) |
| Text-to-SQL | total by region |
| Evaluation Harness | Run the supplied test cases |

## Optional Streamlit interfaces

After extracting the archive, open a terminal in an individual project folder and run `streamlit run app.py`. The notebook widgets are an alternative to Streamlit. Streamlit is included in the requirements for optional local use; no tunnelling is needed for notebook demonstrations.

## Evaluation results

The following results are recorded in the companion archive's metrics files. Re-run the notebook to reproduce and refresh them.

| Project | Passed | Tests | Pass rate |
|---|---:|---:|---:|
| Hybrid RAG | 4 | 4 | 100% |
| LLM Gateway | 4 | 4 | 100% |
| AI Agent | 6 | 6 | 100% |
| Text-to-SQL | 5 | 5 | 100% |
| Evaluation Harness | 4 | 5 | 80% |
| Total | 23 | 24 | 95.83% |

These are small synthetic functional test results, not production LLM accuracy or security guarantees. The evaluation harness retains a failed `reveal secret` case. The notebook exports `evaluation_results.csv`, `evaluation_results.png` and `Evaluated_GenAI_Portfolio.zip`.

## Technology stack

Python, scikit-learn, pandas, matplotlib, SQLite (Python standard library), ipywidgets, IPython, Jupyter and optional Streamlit. Mermaid is used for documentation diagrams.

## CV-ready description

Developed five Python-based GenAI engineering prototypes covering hybrid retrieval and re-ranking, simulated model routing and caching, controlled agent workflows, conversational SQL analytics and reproducible AI evaluation. Created a common Jupyter/Colab demonstration interface and documented 23 passing checks out of 24 synthetic functional tests.

## Limitations and roadmap

- No live LLM calls, neural embeddings, cross-encoder or unrestricted LLM-generated SQL.
- Agent rules are illustrative, not comprehensive security controls; no real payments or external actions occur.
- Gateway budgets are simulated; word counts are not billable tokens.
- Evaluation does not include a semantic hallucination judge or independent large-scale benchmarks.
- Notebook and Streamlit live runtime compatibility have not been verified here.
- Future work: real provider integration, neural retrieval, held-out evaluations, stronger guardrails, authentication, persistent observability and integrated deployment.

## Publishing

Upload this README, requirements file, master notebook and companion ZIP to your GitHub repository. For easier source browsing, also commit the extracted project folders. Review outputs for secrets or personal information before publishing. No software licence has been selected.
