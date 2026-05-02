# Healthcare-chatbot-guardrails-langchain-agents
Building a safer healthcare chatbot with LangChain Agents using medical safety filters, patient PII protection, human-in-the-loop appointment approval, and response validation guardrails.


This README is for `medical_guardrails.ipynb`, a healthcare chatbot example with layered guardrails using LangChain middleware.

The notebook is for learning and prototyping. It is not a production medical system and should not be used to provide diagnosis, treatment, or emergency care.

## What It Covers

- Healthcare-specific input filtering for harmful or off-topic requests
- Patient PII protection with email redaction and credit card masking
- Human-in-the-loop approval before booking appointments
- Medical disclaimers automatically added to chatbot responses
- Tool-based healthcare workflows for symptoms, medication information, and appointments
- A layered guardrail design using LangChain agent middleware

## Notebook Structure

`medical_guardrails.ipynb` includes:

- `HealthcareSafetyFilter`: blocks unsafe topics such as drug synthesis, self-harm instructions, weapons, and hacking
- `MedicalOutputValidator`: appends a medical disclaimer when needed
- Healthcare tools:
  - `search_symptoms`
  - `book_appointment`
  - `get_medication_info`
- A `healthcare_bot` agent with safety, privacy, and approval middleware
- Tests for safe medical queries, PII redaction, blocked requests, and appointment approval

## Setup

Create a `.env` file in this directory with the API key for your configured provider:

```env
OPENROUTER_API_KEY=your_openrouter_api_key
```

If you use OpenAI directly instead of OpenRouter, use:

```env
OPENAI_API_KEY=your_openai_api_key
```

## Install Dependencies

Install the core packages used by the notebook:

```bash
pip install langchain langchain-openai langchain-openrouter langgraph python-dotenv
```

## Run

Start Jupyter:

```bash
jupyter notebook medical_guardrails.ipynb
```

Then run the cells from top to bottom.

## Safety Notes

This notebook demonstrates guardrail patterns, but real healthcare applications need stronger controls, clinical review, privacy compliance, audit logging, monitoring, and emergency escalation. Always involve qualified healthcare and compliance professionals before using similar systems with real patients or protected health information.

