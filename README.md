
# llm-evaluation-toolkit

A small, deterministic toolkit for scoring LLM responses against explicit rubrics.

[![CI](https://github.com/vijeta764/llm-evaluation-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/vijeta764/llm-evaluation-toolkit/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Most LLM evaluation demos hide the scoring logic inside a prompt. This project takes the opposite approach: the rubric is data, every check is deterministic, and every score can be explained from the report.

It is designed for regression testing prompts and model changes in CI, where a repeatable score matters more than a persuasive paragraph from another model.

## Features

- Rubrics defined in JSON, with weighted criteria and a pass threshold
- Deterministic checks: required terms, forbidden terms, response length, and valid JSON output
- JSONL evaluation cases, so datasets stay easy to review in pull requests
- Machine-readable JSON reports and a human-readable Markdown summary
- A CLI exit code that can gate CI when the average score drops below a threshold
- No runtime dependencies and no API key required

## Quick Start

```bash
git clone https://github.com/vijeta764/llm-evaluation-toolkit.git
cd llm-evaluation-toolkit
python -m pip install -e .
llm-eval evaluate \
  --rubric examples/rubric.json \
  --cases examples/cases.jsonl \
  --out report.json \
  --markdown report.md
```

Example output:

```text
Evaluated 3 cases. Average score: 0.80. Passed: 2/3.
```

## How Scoring Works

Each criterion has a weight and one check. A case score is the weighted average of its criterion scores, so important criteria can count more than minor formatting rules.

| Check | What it verifies |
| --- | --- |
| `required_terms` | Every listed term appears in the response |
| `forbidden_terms` | No listed term appears in the response |
| `max_words` | The response stays within a word limit |
| `valid_json` | The response parses as JSON, optionally with required keys |

Scores are between `0.0` and `1.0`. A case passes when its score is greater than or equal to the rubric threshold.

## Example Rubric

```json
{
  "name": "support-answer-v1",
  "pass_threshold": 0.8,
  "criteria": [
    {
      "id": "mentions-refund-window",
      "description": "States the refund window",
      "weight": 2,
      "check": {"type": "required_terms", "terms": ["30 days"]}
    },
    {
      "id": "no-absolute-promise",
      "description": "Avoids guaranteeing an outcome",
      "weight": 1,
      "check": {"type": "forbidden_terms", "terms": ["guaranteed"]}
    }
  ]
}
```

## Project Structure

```text
.
├── examples/                  # Synthetic rubric and evaluation cases
├── src/llm_evaluation_toolkit/
│   ├── checks.py              # Deterministic response checks
│   ├── cli.py                 # Command-line interface
│   ├── io.py                  # JSON and JSONL loading, report writing
│   ├── models.py              # Rubric, case, and report data models
│   └── scoring.py             # Weighted scoring and aggregation
├── tests/                     # Unit and CLI tests
├── pyproject.toml             # Packaging, Ruff, and pytest configuration
└── .github/workflows/ci.yml   # Lint and test workflow
```

## Development

```bash
python -m pip install -e ".[dev]"
ruff check src tests
ruff format --check src tests
pytest
```

## Design Decisions

- **Deterministic first.** Checks that can be verified in code should not be delegated to a model judge. This keeps CI fast, cheap, and repeatable.
- **Rubrics as data.** Evaluation criteria change more often than scoring code, so they live in versioned JSON files that can be reviewed like code.
- **Explainable reports.** Every criterion score includes a short reason, so a failing case can be debugged without rerunning the evaluation.
- **No runtime dependencies.** The toolkit runs anywhere Python runs, which makes it easy to add to an existing pipeline.

## Limitations

This toolkit verifies explicit, checkable properties of a response. It does not judge tone, factual correctness, or reasoning quality. Those need human review or a separately validated model judge, and their scores should be reported separately rather than mixed into deterministic checks.

## Author

Built by Vijeta Sharma, Senior Full Stack Developer.

## License

MIT. See [LICENSE](LICENSE).
