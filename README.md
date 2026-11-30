# ClaudeAcademyAPI

Code for the [Building with the Claude API](https://academy.claude.com/courses/building-with-the-claude-api/) course from Claude Academy.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
ant auth login   # or: export ANTHROPIC_API_KEY=...
```

## Run

Each lesson is a standalone script:

```bash
python lessons/multi_turn.py
```

Generate the eval dataset (never overwrites an existing one):

```bash
python evals/generate_dataset.py
```

Run the prompt eval (makes paid API calls, two per test case):

```bash
python evals/run_eval.py            # all test cases
python evals/run_eval.py --limit 3  # first 3 only
```

## Documentation

Visual docs live in `docs/` as standalone HTML pages; open them in a browser:

| Page | What it shows |
|------|---------------|
| [docs/architecture.html](docs/architecture.html) | How the modules fit together: lessons, `client.py`, evals and the API |
| [docs/workflow.html](docs/workflow.html) | Developer workflow: setup, lessons, dataset, eval loop, git (pt-BR) |
| [docs/call-graph.html](docs/call-graph.html) | Function calls between files, down to the SDK (pt-BR) |
| [docs/course-comparison.html](docs/course-comparison.html) | Lesson-by-lesson code comparison with the course, lessons 1-11 (pt-BR) |
| [docs/file-structure-vs-course.html](docs/file-structure-vs-course.html) | Course file layout vs this project's layout (pt-BR) |

The course comparisons reflect the course pages as read on 2026-11-30.

## Current structure

```
ClaudeAcademyAPI/
├── docs/                        # visual docs (HTML)
├── src/
│   └── academy/
│       ├── __init__.py
│       └── client.py            # client, model, message helpers, chat
├── lessons/                     # one runnable script per lesson
│   ├── multi_turn.py
│   ├── system_prompts.py
│   ├── streaming.py
│   └── structured_data.py
├── evals/
│   ├── generate_dataset.py      # run manually
│   ├── run_eval.py              # reads dataset, runs prompt, grades
│   ├── graders.py               # code and model graders
│   ├── datasets/
│   │   └── aws_tasks.json       # versioned
│   └── results/                 # gitignored, created by run_eval.py
├── pyproject.toml
└── README.md
```

## Ideal structure

Target layout as the course progresses:

```
ClaudeAcademyAPI/
├── docs/                        # visual docs (HTML)
├── src/
│   └── academy/
│       ├── __init__.py
│       └── client.py            # client, model, message helpers, chat
├── lessons/                     # one runnable script per lesson
│   ├── multi_turn.py
│   ├── system_prompts.py
│   ├── streaming.py
│   └── structured_data.py
├── evals/
│   ├── generate_dataset.py      # run manually
│   ├── run_eval.py              # reads dataset, runs prompt, grades
│   ├── graders.py               # code and model graders
│   ├── datasets/
│   │   └── aws_tasks.json       # versioned
│   └── results/                 # gitignored
├── tests/                       # pytest, no real API calls
│   ├── test_client.py
│   └── test_graders.py
├── pyproject.toml
└── README.md
```

## Branches

- `develop`: default branch, all development happens here
- `main`: releases only, updated by merging `develop`
