# Multi-Agent AI System
A Modular Multi-Agent AI System to Intelligently Classify and Extract Information from Diverse Input Formats like Email and JSON.

- About This Project

This project is a simple yet powerful Multi-Agent AI system that can handle inputs in different formats like **JSON or **Email**. It classifies the input type with simple rule-based keyword matching and routes the information to the right agent for processing.

The system also keeps a shared memory, so agents can remember important details like who sent the message, what it was about, and when it was received. This helps in maintaining context and allows the agents to work together smoothly.

## What You’ll Find Here

- *Classifier Agent:* The brain that decides what the input is and where it should go.
- *JSON Agent:* Handles structured data from JSON files, cleans it up, and checks for missing information.
- *Email Agent:* Reads emails, picks out sender info and urgency, and formats it nicely.
- *Shared Memory:* Keeps track of all the important info so nothing gets lost between agents.

## Technologies Used

- Python 3.x (main programming language)
- Python standard library only — no third-party dependencies (see `requirements.txt`)
- In-memory shared memory store (`memory/memory_store.py`); no LLM, database, or external service is used
- Rule-based keyword matching for classification; JSON parsing and email text processing with the standard library

## How This Project Is Organized

multi_agent_ai_system/ │ ├── agents/                # All the agents live here │   ├── classifier_agent.py │   ├── email_agent.py │   └── json_agent.py │ ├── memory/                # Shared memory module │   └── memory_store.py │ ├── sample_inputs/         # Example files for testing │   ├── sample_email.txt │   └── sample_invoice.json │ ├── utils/                 # Helper functions used throughout │   └── file_reader.py │ ├── main.py                # Entry point to run the system └── README.md

## How to Run This Project

1. First, clone this repo:

```bash
git clone https://github.com/yadavshruti6/MultiAgentAI.git
cd MultiAgentAI

2. Set up a virtual environment and install the dependencies:



python -m venv .venv
source .venv/bin/activate      # On Linux or macOS
.venv\Scripts\activate         # On Windows
pip install -r requirements.txt

3. Run the system (it processes the bundled email and JSON samples and prints the memory log):



python main.py

Note: `main.py` takes no `--input` flag — it reads `sample_inputs/sample_email.txt` and a hardcoded JSON sample. PDF input is not supported.

Sample Output

Here is an example of what the output looks like after processing an email:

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


About Me

I am Shruti Yadav, an Electronics and Communication Engineering student at IIIT Kota. I am passionate about AI and full-stack development, and this project is a reflection of my enthusiasm for building smart systems that can automate and simplify real-world tasks.

Feel free to reach out to me at shrutiyadav7861@gmail.com or visit my GitHub profile yadavshruti6.
