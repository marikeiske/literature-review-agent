# Contributing

Thank you for helping improve trustworthy AI-assisted scientific research.

## Getting started

Fork the repository, create a feature branch, and follow the setup instructions in [README.md](README.md). Install development dependencies:

```sh
pip install -r requirements-dev.txt
python -m playwright install chromium
pytest
ruff check .
```

Read [AGENTS.md](AGENTS.md) before modifying agent behavior.

## What to contribute

- Reproducible bug reports and regression tests.
- Citation verification, retrieval and refusal improvements.
- Accessibility, documentation and cross-platform setup.
- Evaluation methodology and security improvements.

Open an issue before major architectural changes. Describe the expected behavior, reproduction steps, environment and relevant sanitized logs. Never include API keys, private research data or copyrighted PDFs.

## Pull requests

Keep changes focused, explain the motivation, add tests, and report the checks actually run. Preserve read-only tool permissions, bounded tool calls, citation traceability and human approval before persistence. Do not treat numeric citation verification as semantic entailment. Use synthetic or appropriately licensed fixtures. For benchmark changes, document the model, configuration, corpus and evaluation procedure; distinguish measured results from hypotheses.

Contributions to the source code are under the project's MIT license. See [LICENSE](LICENSE) and the [roadmap](ROADMAP.md).
