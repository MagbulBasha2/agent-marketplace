# Agent Marketplace

A Flask app to register, list, run and delete small text-processing agents, with a web interface and a JSON API.

The agents are rule-based Python functions, not language models. The project is about the backend: data model, API, validation and automated checks.

![Agent list](screenshots/Available-agents.png)

## Agents

| Type | What it does |
|---|---|
| Text Summarizer | Returns the first three sentences |
| Sentiment Analyzer | Counts positive and negative keywords |
| Keyword Extractor | Finds repeated words, ignoring stop words |
| Language Detector | Guesses the language from the script and common English words |
| Text Cleaner | Removes special characters and extra spaces |
| FAQ/QA Bot | Answers a fixed set of questions |

## Run it

```bash
git clone https://github.com/MagbulBasha2/agent-marketplace.git
cd agent-marketplace
pip install -r requirements.txt
python seed_data.py      # optional sample agents
python app.py            # http://127.0.0.1:5000
```

Run the checks with `python test_app.py`. GitHub Actions is set up to run on every push.

## API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/agents` | List agents |
| `GET` | `/api/agents/<id>` | Get one agent |
| `POST` | `/api/run/<id>` | Run an agent on `input_text` |

```bash
curl -X POST http://localhost:5000/api/run/1 \
  -H "Content-Type: application/json" \
  -d '{"input_text": "This is amazing! I love this product."}'
```

## Design

- SQLite table `agents`, with an `is_deleted` flag so that deleting an agent keeps its record
- Input checks with clear error messages
- Stack: Python, Flask, SQLite, Jinja2, GitHub Actions

ChatGPT helped with the first version of the code.
