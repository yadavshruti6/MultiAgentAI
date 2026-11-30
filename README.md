# Multi-Agent AI System

A modular multi-agent system in Python that classifies inputs in different formats — **JSON or email** — and routes each one to the right agent for processing.

## Status

**Working.** A command-line / library project, not a web app — there is nothing to deploy and no live demo. Run it locally with `python main.py`.

Verified 30 Nov 2026: `main.py` exits 0 and the classifier harness passes **4/4**.

## What it does

- The **Classifier Agent** decides what an input is (JSON or email) using rule-based keyword matching, and routes it to the right agent.
- The **JSON Agent** handles structured data from JSON, cleans it up, and checks for missing information.
- The **Email Agent** reads emails, picks out sender info and urgency, and formats the result.
- A **shared memory store** keeps track of important details — who sent the message, what it was about, when it was received — so agents keep context between steps.

Honest scope note: classification is **rule-based keyword matching**, not a machine-learning model, and there is **no LLM, database, or external service** involved. The agents are small deterministic Python modules, not autonomous AI agents.

## Project structure

```text
├── agents/                # All the agents live here
│   ├── classifier_agent.py
│   ├── email_agent.py
│   └── json_agent.py
├── memory/                # Shared memory module
│   └── memory_store.py
├── sample_inputs/         # Example files for testing
│   ├── sample_email.txt
│   └── sample_invoice.json
├── utils/                 # Helper functions
│   └── file_reader.py
├── main.py                # Entry point
└── README.md
```

## How to run

1. Clone this repo:

```bash
git clone https://github.com/yadavshruti6/MultiAgentAI.git
cd MultiAgentAI
```

2. Set up a virtual environment and install the dependencies:

```bash
python -m venv .venv
source .venv/bin/activate      # On Linux or macOS
# .venv\Scripts\activate       # On Windows
pip install -r requirements.txt
```

3. Run the system (it processes the bundled email and JSON samples and prints the memory log):

```bash
python main.py
```

Note: `main.py` takes no `--input` flag — it reads `sample_inputs/sample_email.txt` and a hardcoded JSON sample. PDF input is not supported.

### Sample output

```json
{
  "format": "Email",
  "intent": "RFQ",
  "extracted_data": {
    "sender": "shruti@company.com",
    "urgency": "High",
    "formatted_for_crm": true,
    "original_content": "Request for Quote email content here..."
  }
}
```

## Tech stack

- Python 3.x (main programming language)
- Python standard library only — no third-party dependencies (see `requirements.txt`)
- In-memory shared memory store (`memory/memory_store.py`); no LLM, database, or external service
- Rule-based keyword matching for classification; JSON parsing and email text processing with the standard library

## Testing

```bash
python main.py              # end-to-end run over the bundled samples, exit 0
```

Verified 30 Nov 2026: `main.py` exits 0 and the classifier harness passes **4/4**.

## Known limitations

- Rule-based classification only — unusual phrasing or new formats will be misclassified.
- In-memory store only; nothing is persisted between runs.
- No CLI flags, no PDF support, no external integrations.

---

## Author

Built by **Shruti Yadav** — B.Tech ECE, IIIT Kota (Class of 2027). [GitHub](https://github.com/yadavshruti6) · [LinkedIn](https://www.linkedin.com/in/shruti-yadav-57108a2a3/)
