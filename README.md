# Agentic AI Patterns

A notebook-first repository of practical patterns for building agentic AI systems with Python, LangChain, LangGraph, LangSmith, tools, retrieval, and evaluation.

## Architecture / workflow

```mermaid
flowchart LR
    A[Request] --> B[Routing and policy]
    B --> C[Tools and retrieval]
    B --> D[Model reasoning]
    C --> E[Validation and evaluation]
    D --> E
    E --> F[Response]
```

Architecture patterns covered across the notebooks.

## Engineering patterns

- LangChain tools, structured outputs and LangGraph workflow design.
- Retrieval, routing, guardrails, prompt injection testing and failure handling.
- Model selection, LangSmith evaluation and regression testing.
- Streaming, human review, multimodal workflows, SQL agents and OCR.
- Observability, PEFT, MLflow and Airflow integration patterns.

## Repository structure

- `notebooks/00_overview.ipynb`
- `notebooks/01_langchain_tools.ipynb`
- `notebooks/02_rag_and_retrieval.ipynb`
- `notebooks/03_agentic_workflows.ipynb`
- `notebooks/04_evals_and_guardrails.ipynb`
- `notebooks/05_langsmith_langgraph_modern_stack.ipynb`
- `notebooks/06_ai_capabilities_playbook.ipynb`
- `notebooks/07_prompt_injection_and_safety.ipynb`
- `notebooks/08_structured_outputs_and_tools.ipynb`
- `notebooks/09_model_selection_and_comparison.ipynb`
- `notebooks/10_grafana_and_peft_playbook.ipynb`
- `notebooks/11_mlops_mlflow_airflow_playbook.ipynb`
- `notebooks/12_end_to_end_agentic_mlops_stack.ipynb`
- `notebooks/13_sql_agents_and_data_tools.ipynb`
- `notebooks/14_multimodal_ocr_and_document_ai.ipynb`
- `notebooks/15_retries_fallbacks_and_error_handling.ipynb`
- `notebooks/16_tool_calling_patterns_and_routing.ipynb`
- `notebooks/17_langsmith_evals_and_regression_testing.ipynb`
- `notebooks/18_multimodal_agent_patterns.ipynb`

## Installation and usage

Open the notebooks in Jupyter or VS Code. Install the dependencies in `requirements.txt` and configure model or service credentials only for notebooks that require them.

Configure optional integrations according to the selected notebook.
