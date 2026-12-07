# LLM-as-a-Judge Evaluation for RAG

A hands-on notebook for building and validating four LLM-as-a-judge metrics for Retrieval-Augmented Generation (RAG).

The notebook uses Qwen3.5-9B and Outlines to produce structured judgments, then compares them with hand-labeled examples.

## Metrics

| Metric | What it evaluates |
|---|---|
| Correctness | Whether an answer matches the reference answer |
| Answer relevance | Whether an answer addresses the question |
| Groundedness | Whether an answer is supported by retrieved documents |
| Retrieval relevance | Whether retrieved documents help answer the question |

## Run the notebook

1. Open `rag-eval.ipynb` in Google Colab.
2. Select a GPU runtime. The notebook recommends an A100.
3. Run the cells from top to bottom. The notebook installs its dependencies and downloads the model.

The model is large, so running locally requires a suitable GPU and enough memory.

## Evaluation approach

Each metric uses labeled examples with expected judgments. The notebook reports both the score and the judge’s agreement with those labels.

These examples are instructional, not a general benchmark. LLM judgments can be wrong, so validate evaluators against data and human labels relevant to your own system.

## Tech stack

- Python and Jupyter
- Hugging Face Transformers
- Qwen3.5-9B
- Outlines
- Pydantic