# Agentic AI Patterns

A notebook-first repository of practical patterns for building agentic AI systems with Python, LangChain, LangGraph, LangSmith, tools, retrieval, and evaluation.

**Status:** Notebook-based engineering reference.

## Problem and approach

Agent systems combine orchestration, tools, model decisions and evaluation. The notebooks isolate these patterns for focused experimentation.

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

Conceptual reference architecture across notebooks, not a single deployed graph.

## Advantages and trade-offs

Small examples isolate engineering concepts and make them easier to adapt. Integrating them into a service requires independent testing, configuration and operational controls.

## Core capabilities

- General agentic AI patterns across domains
- Python-first implementation notes
- LangChain tool usage and structured outputs
- LangGraph workflow design
- LangSmith tracing, datasets, and evals
- Retrieval, routing, and guardrails
- Prompt and chain design tips
- Evaluation and debugging habits
- Modern tricks like streaming, human review, and fallback paths
- Full-stack AI capability patterns across text, tools, memory, multimodal, and orchestration
- Safety testing, structured outputs, and model selection patterns
- Observability and adaptation patterns with Grafana and PEFT
- MLOps patterns with MLflow and Airflow
- SQL agents, OCR pipelines, tool routing, and failure-handling patterns for production systems
- A practical eval-and-regression mindset for keeping agents reliable over time
- An end-to-end stack playbook that ties everything together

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

## Limitations

Notebook-based reference implementations and design notes. Some examples describe optional integrations rather than complete deployments. Use the tested application repositories for end-to-end execution examples.

## Testing and benchmarks

Run individual notebooks and inspect their evaluation outputs. No unified automated regression suite or measured benchmark is established.

## License

No explicit license file is present.
