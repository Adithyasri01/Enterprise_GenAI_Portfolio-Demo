# Enterprise GenAI Engineering Portfolio

**Author:** Adithya Kumar Sridhar  
**Release:** Enhanced public-benchmark research implementation  
**Environment:** Google Colab / Jupyter Notebook / Python  
**Focus:** Generative AI, Information Retrieval, LLMOps, AI Security, Text-to-SQL and Responsible AI

## Overview

Five independent research-oriented Python projects explore practical Generative AI engineering using publicly released benchmark datasets, pretrained language models and reproducible evaluation pipelines. The portfolio extends the original synthetic functional demonstration with neural retrieval, prompt injection classification, schema-aware SQL generation and conditional language model scoring.

A master notebook executes all five experiments in sequence. Individual notebooks support independent experimentation. Internet access is required for dataset and model acquisition; a GPU is recommended for neural inference. No paid LLM API is required by the supplied implementations.

## Projects

| Project | Enhanced implementation | Dataset |
|---|---|---|
| [01. Enterprise Hybrid RAG](01-Enterprise-Hybrid-RAG/) | Word-level TF-IDF, dense MiniLM embeddings, reciprocal rank fusion and neural cross-encoder reranking | SciFact |
| [02. Intelligent LLM Gateway](02-Intelligent-LLM-Gateway/) | Instruction-length workload analysis and simulated short/long routing | Stanford Alpaca |
| [03. Secure Agentic AI](03-Secure-Agentic-AI/) | Word and character TF-IDF feature fusion, class-balanced logistic regression and held-out prompt injection classification | Deepset Prompt Injections |
| [04. Conversational SQL Analyst](04-Conversational-SQL-Analyst/) | Schema-conditioned Qwen2.5-Coder SQL generation, foreign-key context and SQLGlot normalisation | Spider |
| [05. LLM Evaluation Harness](05-LLM-Evaluation-Harness/) | Qwen2.5 conditional token likelihood and candidate answer ranking | TruthfulQA |

## Architecture

```mermaid
flowchart TD
    U[Researcher] --> N[Master Colab or Jupyter notebook]
    N --> D[Dataset acquisition and validation]
    D --> M[Dataset manifest and private archive]
    N --> R[01 Hybrid retrieval and reranking]
    N --> G[02 Workload routing simulation]
    N --> A[03 Prompt injection classifier]
    N --> S[04 Schema-aware SQL generation]
    N --> E[05 Language model answer ranking]
    D --> R
    D --> G
    D --> A
    D --> S
    D --> E
    R --> V[Evaluation and status reporting]
    G --> V
    A --> V
    S --> V
    E --> V
    S --> P[SQL prediction CSV]
    V --> C[Enhanced benchmark results CSV]
    B[Preserved baseline CSV] --> X[Performance comparison]
    C --> X
```

The notebook orchestrates independent experiments rather than an integrated production agent or deployed microservice architecture.

## Repository structure

```text
Enterprise-GenAI-Engineering-Portfolio/
    README.md
    PORTFOLIO.md
    requirements.txt
    .gitignore
    Enterprise_GenAI_Benchmark_Colab.ipynb
    Public_Benchmark_Datasets.ipynb
    download_datasets.py
    01-Enterprise-Hybrid-RAG/
    02-Intelligent-LLM-Gateway/
    03-Secure-Agentic-AI/
    04-Conversational-SQL-Analyst/
    05-LLM-Evaluation-Harness/
    results/
        baseline_benchmark_results.csv
```

Each project folder contains its named experiment notebook, `Download_Dataset.ipynb`, `README.md`, `requirements.txt` and `.gitignore`. The master notebook can run without the individual folders because it contains the experiment implementations directly.

## Dataset sources and provenance

| Dataset | Source | Evaluation purpose |
|---|---|---|
| SciFact | [Allen Institute for AI / SciFact](https://github.com/allenai/scifact), distributed through [BEIR](https://github.com/beir-cellar/beir) | Scientific evidence retrieval using test relevance judgements |
| Stanford Alpaca | [Stanford Alpaca](https://github.com/tatsu-lab/stanford_alpaca) | Generated instruction workload distribution; not human conversation logs |
| Prompt Injections | [Deepset](https://huggingface.co/datasets/deepset/prompt-injections) | Supervised classification using supplied training and test splits |
| Spider | [Official Spider project](https://yale-lily.github.io/spider), [dataset mirror](https://huggingface.co/datasets/xlangai/spider) | SQL generation on validation questions using database schema metadata |
| TruthfulQA | [TruthfulQA research repository](https://github.com/sylinrl/TruthfulQA) | Ranking supplied correct and incorrect answer candidates |

Run `Public_Benchmark_Datasets.ipynb` to download datasets separately. The acquisition workflow includes HTTP retries, format checks, a SciFact checksum check, SHA-256 fingerprints and a manifest recording successful and blocked downloads. The SQL experiment additionally fetches Spider schema metadata during execution.

Raw datasets are not bundled in this repository. The downloader creates `Public_Benchmark_Datasets_private.zip` containing validated files and the manifest. Review upstream licences and model terms before redistribution; public availability does not automatically grant unrestricted redistribution or commercial use.

## Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and upload [Enterprise_GenAI_Benchmark_Colab.ipynb](Enterprise_GenAI_Benchmark_Colab.ipynb).
2. Select **Runtime > Change runtime type > T4 GPU** (or another available GPU).
3. Select **Runtime > Run all**. Dependencies, datasets and pretrained models are acquired during execution.
4. Inspect dataset validation and each experiment's status. A blocked experiment is not a successful evaluation.
5. Download `enhanced_benchmark_results.csv` and, if generated, `sql_predictions.csv` from the Files panel before ending the session.
6. Preserve the original baseline CSV and compare only like-for-like metrics and evaluation samples.

For independent execution, open the individual project notebooks in numbered order. GPU availability, download access and runtime limits may affect completion.

## Local Jupyter

From the extracted repository root, install dependencies in an isolated Python environment with a compatible PyTorch installation:

```bash
python -m pip install -r requirements.txt
python -m pip install notebook torch
jupyter notebook
```

Open the master notebook and run all cells. Select a Python kernel with the installed dependencies. For GPU execution, install the PyTorch build appropriate to your CUDA environment. The separate dataset notebook contains a Colab-specific download cell; outside Colab, retrieve its generated archive directly from the working directory or use the Python downloader.

```bash
python download_datasets.py
```

## Technical implementation and evaluation

### 01. Enterprise Hybrid RAG

Combines TF-IDF lexical scores with normalised `all-MiniLM-L6-v2` embeddings. Reciprocal rank fusion combines the top 100 candidates from each retriever, followed by `ms-marco-MiniLM-L-6-v2` cross-encoder reranking of the top 50. Evaluation reports Recall@10 and MRR@10 using SciFact test relevance judgements. This experiment evaluates retrieval, not generated answers.

### 02. Intelligent LLM Gateway

Analyses Stanford Alpaca instruction and input word counts. Requests containing at most 100 words are assigned to the short route; longer requests are assigned to the long route. Reports workload counts, not routing accuracy, actual latency, provider costs or billable tokens. No live provider calls are made.

### 03. Secure Agentic AI

Combines word (1–2 gram) and character (3–5 gram) TF-IDF features with class-balanced logistic regression (`C=10`, `max_iter=2000`, `random_state=42`). Fits on the supplied training split and evaluates on the test split using accuracy, macro F1 and a printed confusion matrix. This is a prompt injection classifier, not an end-to-end agent security evaluation.

### 04. Conversational SQL Analyst

Uses `Qwen/Qwen2.5-Coder-1.5B-Instruct` with database table names, columns and foreign-key relationships. Deterministic decoding generates SQL for validation questions without providing their reference SQL to the model. SQLGlot parses and normalises predictions for exact-match comparison. Reports schema coverage, parse rate and normalised exact match; exports predictions and references for error analysis. SQL is not executed against databases.

### 05. LLM Evaluation Harness

Uses `Qwen/Qwen2.5-1.5B-Instruct` to score supplied correct and incorrect answer candidates by mean conditional token log probability. Reports the fraction of evaluated questions where the highest-scoring candidate is labelled correct. This is a candidate-ranking experiment, not the official full TruthfulQA evaluation or a free-form hallucination detector.

## Evaluation results

The following measured baseline results are preserved in [baseline_benchmark_results.csv](results/baseline_benchmark_results.csv), supplied from the earlier Colab run. They are not results of the enhanced models.

| Project | Samples | Baseline metric | Measured baseline | Enhanced result |
|---|---:|---|---:|---|
| Hybrid RAG | 300 | Recall@10 | 78.03% | Pending execution |
| Hybrid RAG | 300 | MRR@10 | 58.05% | Pending execution |
| LLM Gateway | 52,002 | Short / long routes | 51,945 / 57 | Pending execution |
| Agent Security | 116 | Accuracy | 86.21% | Pending execution |
| Agent Security | 116 | Macro F1 | 86.10% | Pending execution |
| Text-to-SQL | 1,034 | Exact match | 0.00% | Pending execution |
| LLM Evaluation | 790 | Candidate accuracy | 49.75% | Pending execution |

The earlier SQL retrieval baseline had zero database coverage on unseen validation schemas. Schema-conditioned generation is designed to address this limitation; improvement must be measured, not assumed. The metrics measure different tasks and should not be averaged into an overall portfolio accuracy.

## Generated outputs

| File | Purpose |
|---|---|
| `datasets/manifest.json` | Dataset sources, validation status and fingerprints |
| `Public_Benchmark_Datasets_private.zip` | Validated dataset files for local research use |
| `enhanced_benchmark_results.csv` | Measured metrics and experiment completion or failure status |
| `sql_predictions.csv` | SQL predictions and reference queries for error analysis |

Outputs are generated during execution and may be absent if the corresponding experiment fails. Review licences and data content before publishing generated artifacts.

## Technology stack

Python, PyTorch, scikit-learn, pandas, NumPy, Hugging Face Datasets and Transformers, Sentence Transformers, Accelerate, SQLGlot, PyArrow, Requests, Google Colab, Jupyter Notebook and Mermaid.

## Reproducibility and limitations

- The enhanced notebooks have been syntax- and format-checked, but full enhanced runtime results have not been independently verified. No accuracy improvement is claimed until execution.
- Dependencies and model revisions are not pinned; upstream changes may affect reproducibility. Record package versions, model revisions, hardware and dataset hashes for future runs.
- Pretrained model exposure to benchmark data cannot be ruled out. No independent contamination audit has been conducted.
- Retrieval scores do not establish generated answer correctness. Gateway routing is simulated and does not measure service quality or cost.
- Prompt injection classification does not guarantee secure agent behaviour. SQL parsing does not guarantee correctness or safe execution; normalised string match is not execution accuracy.
- TruthfulQA candidate ranking does not establish general model truthfulness. No production deployment, authentication, persistent observability or integrated Streamlit interface is supplied in this release.

## Roadmap

Introduce controlled baseline-versus-enhanced ablations, pinned environments, retrieval-grounded answer generation, live provider routing with measured latency and cost, adversarial agent evaluation, read-only SQL execution accuracy, official TruthfulQA scoring and automated regression testing. Publish measured results and error analyses before making performance claims.

## Author

**Adithya Kumar Sridhar**  
[GitHub](https://github.com/adithyaksridhar) | [LinkedIn](https://www.linkedin.com/in/adithyakumar-sridhar)
