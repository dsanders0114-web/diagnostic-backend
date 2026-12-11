# Diagnostic Copilot — Backend

**AI-assisted technical knowledge retrieval and human-centered diagnostic decision support.**

Diagnostic Copilot is a self-hosted prototype that explores how AI can improve access to technical documentation and support engineering workflows. It combines retrieval-augmented generation (RAG), multimodal input, and a Python API to help qualified personnel investigate equipment questions without treating AI as the final decision-maker.

[Frontend repository](https://github.com/dsanders0114-web/diagnostic--frontend)

## Features

- Text-based technical inquiries.
- Image attachments for AI-assisted analysis.
- Voice input through OpenAI Whisper transcription (experimental).
- PDF ingestion and semantic retrieval using LangChain and ChromaDB.
- Responses generated using GPT-4o-mini and retrieved document excerpts.
- Source document identifiers returned by the API (not verified citations).
- Safety-oriented instructions and human verification guidance.

## Architecture

```mermaid
flowchart TD
    A[Authorized PDF] --> B[build_db.py: split and embed]
    B --> C[(Local ChromaDB)]
    D[Next.js frontend] --> E[FastAPI diagnostic endpoint]
    E --> F{Audio supplied?}
    F -->|Yes| G[Whisper transcription]
    F -->|No| H[Text search query]
    G --> H
    H --> C
    C --> I{Documents retrieved?}
    I -->|No| J[Insufficient documentation response]
    I -->|Yes| K[GPT-4o-mini with retrieved context and optional image]
    K --> L[Response and source identifiers]
    J --> D
    L --> D
    D --> M[Qualified human verification]
```

The diagram shows the intended flow, including the recently added empty-retrieval check. Human verification is a user responsibility, not an enforced software approval gate.

## Technology stack

| Component | Technology |
| --- | --- |
| API | Python, FastAPI, Uvicorn |
| Language and vision model | OpenAI GPT-4o-mini |
| Audio transcription | OpenAI Whisper |
| Document processing and embeddings | LangChain, PyPDFLoader, OpenAI embeddings |
| Vector storage | ChromaDB |
| User interface | Next.js (separate repository) |

## Getting started

### 1. Prerequisites

- Git and Python (Python 3.12 is a suggested starting environment; dependency compatibility has not yet been verified by a clean install).
- An OpenAI API account, your own API key, and available API billing/credits.
- A PDF that you have permission to process and share with the configured AI provider.

### 2. Clone and install

```bash
git clone https://github.com/dsanders0114-web/diagnostic-backend.git
cd diagnostic-backend
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

### 3. Configure environment variables

Copy `.env.example` to `.env` (PowerShell: `Copy-Item .env.example .env`; macOS/Linux: `cp .env.example .env`). Edit `.env` with your own values:

```env
OPENAI_API_KEY=your_own_key_here
ALLOWED_ORIGINS=http://localhost:3000
```

Keep the real key on the backend. Never commit `.env` or expose the key in frontend code.

### 4. Prepare the knowledge base

Create a `data` folder inside the backend repository and place your authorized PDF at `data/manual.pdf`. The current ingestion script expects this exact filename.

```text
diagnostic-backend/
  data/
    manual.pdf
  build_db.py
  main.py
  .env
  requirements.txt
```

Run the ingestion script from the repository root:

```bash
python build_db.py
```

This creates a local `chroma_db/` directory. Both the PDF and generated database should remain private and excluded from Git. No production manual or prebuilt knowledge base is supplied. If you change documents, rebuild from a clean vector database to avoid mixing old and new content; back up anything you need first.

### 5. Start the backend

```bash
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

API documentation: http://127.0.0.1:8000/docs

The frontend should be configured with `NEXT_PUBLIC_API_URL=http://localhost:8000`.

### 6. Test the API

Use the interactive `/docs` page to send a POST request to `/api/diagnose` with a question about your test PDF:

```json
{
  "message": "Summarize the maintenance intervals described in the supplied document.",
  "image": null,
  "audio": null
}
```

The response contains `reply`, `sources`, and `transcription`. Source identifiers refer to retrieved documents, not necessarily individually verified statements or page citations. Requests are independent; persistent conversation memory is not implemented in the reviewed code.

## Safety, privacy and costs

- This project is a decision-support prototype, not a certified safety system, control system, or substitute for qualified personnel. Do not rely on AI output to authorize work, repairs, equipment adjustments, or safe operation.
- Follow applicable safety procedures, manufacturer instructions and site requirements. Treat outputs as unverified until reviewed by a qualified person.
- Document retrieval and prompt instructions do not guarantee accuracy or relevance. An empty search check is not a complete grounding or safety mechanism.
- OpenAI receives data needed for embedding, transcription and response generation. Use only information that you are authorized to send to that provider. Do not submit confidential documents or personal information without appropriate authorization.
- Use your own API key; model usage and hosting may incur charges. This project does not include a hosted AI service or free API credits.
- The reviewed implementation does not include application-level authentication or rate limiting. Keep the backend bound to loopback for local evaluation. Add authentication, authorization, quotas, monitoring and appropriate deployment safeguards before exposing it to a network or the public. CORS is not authentication.

## Troubleshooting

| Issue | Check |
| --- | --- |
| Missing API key | Verify `.env` exists and contains your own valid key. |
| Manual not found | Confirm `data/manual.pdf` exists relative to the backend root. |
| Insufficient documentation | Build the vector database and use a question supported by the PDF. |
| Frontend cannot connect | Confirm Uvicorn is running, the frontend URL is correct, and the browser origin is allowed. |
| Audio fails | Browser recording format and backend handling may differ; use text input while debugging. |

## Project status

Prototype for local evaluation. A clean installation and end-to-end testing of the latest revision are still required. Do not use in safety-critical production environments. See the frontend repository for its known limitations.

## About the developer

I'm Daryl, a field service engineering professional focused on AI-assisted business process improvement and automation.

Diagnostic Copilot is one example of my approach: understand the process, identify inefficiencies, select the appropriate technology, and keep people in control of important decisions. My broader focus includes workflow analysis, AI agents, API and CRM integrations, document processing, and human-in-the-loop approval systems across business departments.

For business process assessments, customized integrations or automation projects, connect with me through LinkedIn or Upwork:

- LinkedIn: https://www.linkedin.com/company/117154204/admin/dashboard/
- Upwork: (https://www.upwork.com/freelancers/~015bb64c29a440b671?viewMode=1)

**Better processes. Smarter automation. Humans in control.**

## License

A software license must be selected and added to this repository before reuse or redistribution is offered. Public visibility alone does not grant those permissions. Third-party components and documents remain subject to their respective terms.

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

Users are responsible for their own API costs, hosting,
technical documentation, and deployment configuration.

Diagnostic Copilot is provided as a decision-support tool
and does not replace qualified professional judgment.
