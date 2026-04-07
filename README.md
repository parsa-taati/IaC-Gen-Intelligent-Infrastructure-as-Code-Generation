# IaC-Gen-DSPy

IaC-Gen-DSPy generates Terraform HCL from natural-language infrastructure prompts using DSPy, retrieval-augmented context, and validation-driven retry.

## What This Project Does

- Generates Terraform from plain-language prompts.
- Uses a RAG store (JSONL knowledge base) to inject relevant snippet context.
- Validates generated code (Terraform CLI or heuristic fallback) and retries with error feedback.
- Supports benchmarking and side-by-side retrieval comparisons (classic keyword RAG vs Graph RAG).

## Repository Layout

~~~text
.
├── config/
│   └── default_config.yaml
├── examples/
│   ├── basic_usage.py
│   ├── advanced_usage.py
│   ├── rag_builder_example.py
│   └── graph_rag_comparison.py
├── scripts/
│   ├── run_benchmarks.py
│   └── project_summary.py
├── src/
│   └── iac_gen_dspy/
│       ├── core/
│       ├── rag/
│       ├── validation/
│       ├── metrics/
│       └── config/
├── rag_kb.jsonl
├── optimized_metadata_generator.json
├── requirements.txt
└── README.md
~~~

## Prerequisites

- Python 3.8+
- OpenAI API key (for the default model path)
- Terraform CLI (recommended for full validation behavior)
- Optional (RAG builder with local model): Ollama running locally

## Installation

~~~bash
git clone <your-fork-or-repo-url>
cd IaC-Gen-DSPy-main

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
~~~

Set credentials:

~~~bash
export OPENAI_API_KEY="your_api_key"
~~~

You can also put this in a .env file:

~~~text
OPENAI_API_KEY=your_api_key
~~~

## Quick Start

Run the basic end-to-end example:

~~~bash
python examples/basic_usage.py
~~~

Run the advanced example with configuration comparison and report output:

~~~bash
python examples/advanced_usage.py
~~~

## Benchmarks

Run a standard benchmark:

~~~bash
python scripts/run_benchmarks.py --benchmark standard --examples 50
~~~

Run all benchmark groups and generate a showcase report:

~~~bash
python scripts/run_benchmarks.py --benchmark all --showcase
~~~

Common flags:

- --api-key: Override OPENAI_API_KEY
- --output: Custom JSON output file (default: benchmark_results.json)

## RAG and Graph RAG

Compare keyword RAG against Graph RAG retrieval:

~~~bash
python examples/graph_rag_comparison.py
~~~

This prints side-by-side retrieval output and writes metrics to graph_rag_comparison_results.json.

## Build or Refresh the RAG Knowledge Base

Use the RAG builder example:

~~~bash
python examples/rag_builder_example.py
~~~

If using the default local metadata model path, ensure Ollama is available:

~~~bash
ollama pull qwen2:7b
ollama serve
~~~

Expected artifacts:

- optimized_metadata_generator.json
- rag_kb.jsonl

## Core Modules

- src/iac_gen_dspy/core/generator.py: generation, retry, and validation loop.
- src/iac_gen_dspy/core/workflow.py: high-level orchestration for data prep, optimization, evaluation, and single prompt generation.
- src/iac_gen_dspy/rag/store.py: snippet loading and keyword-based retrieval from JSONL.
- src/iac_gen_dspy/rag/graph_rag.py: graph-based retrieval support.
- src/iac_gen_dspy/validation/validator.py: Terraform CLI and heuristic validation.
- src/iac_gen_dspy/metrics/: evaluator and benchmark suite.

## Configuration

Default settings live in config/default_config.yaml, including:

- LLM model and token settings
- dataset split and sizes
- RAG behavior
- generation retry policy
- validation mode
- benchmark/report outputs

## Troubleshooting

- Missing OPENAI_API_KEY:
    - Export the key in your shell or set it in .env.
- Terraform validation not available:
    - Install Terraform CLI, or run with heuristic validation paths where supported.
- Local model connection issues for RAG building:
    - Ensure Ollama is running on http://localhost:11434 and the model is pulled.

## Development

Install development dependencies:

~~~bash
pip install -r requirements-dev.txt
~~~

Contribution guidelines are in CONTRIBUTING.md.

## License

MIT. See LICENSE.
# IaC-Gen-Intelligent-Infrastructure-as-Code-Generation
# IaC-Gen-Intelligent-Infrastructure-as-Code-Generation
