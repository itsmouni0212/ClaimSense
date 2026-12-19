# ClaimSense 🏥
### A Memory-Driven AI Agent for Intelligent Insurance Claim Review

<p align="center">

**Review Smarter. Remember Better. Improve Continuously.**

An AI-powered insurance claim review assistant that learns from historical experiences through persistent memory.

</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Hindsight](https://img.shields.io/badge/Memory-Vectorize%20Hindsight-6C63FF?style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</p>

<p align="center">

**Live Application:** https://claimsensemounikacharitha.streamlit.app/

**Backend API:** https://claimsense-wq9w.onrender.com/docs

**GitHub Repository:** https://github.com/itsmouni0212/ClaimSense

</p>

---

## 💡 The Idea

What if an AI agent could remember why a previous insurance claim encountered problems, retrieve that experience when reviewing a similar claim, and use the knowledge to make its next review more informed?

That is the idea behind **ClaimSense**.

ClaimSense is an AI-powered insurance claim review assistant designed to help hospital billing teams identify potential documentation gaps, recognize review risks, and make more informed decisions before submitting insurance claims.

Unlike conventional rule-based validation systems or stateless AI assistants, ClaimSense integrates **Vectorize Hindsight** as a persistent memory layer.

It retains reviewer feedback, recalls relevant historical experiences, and uses accumulated context to support subsequent claim reviews.

Our central philosophy:

> An intelligent system should not treat every interaction as its first. It should learn from experience, remember relevant outcomes, and use that knowledge responsibly.

---

# 🎯 The Problem

Insurance claim rejections and processing delays can result from missing documentation, authorization gaps, payer-specific requirements, and inconsistencies in claim submissions.

Hospital billing teams often face challenges such as:

- Identifying missing or incomplete supporting documents.
- Understanding payer-specific documentation requirements.
- Repeating mistakes encountered in previous claims.
- Accessing relevant historical denial and correction information.
- Making informed decisions without sufficient historical context.
- Distinguishing actual policy requirements from recurring historical observations.

Traditional validation systems primarily depend on predefined rules. They can identify known requirements, but they often lack a mechanism to retain reviewer experiences and retrieve relevant lessons when similar situations arise.

This creates a significant gap:

**The system may process thousands of claims without effectively learning from what happened in previous reviews.**

# 💡 Our Solution

ClaimSense introduces a memory-driven AI agent that combines:

1. **Claim Intelligence** — evaluates claim information and identifies potential documentation gaps.
2. **Persistent Memory** — retains reviewer feedback and relevant historical experiences using Hindsight.
3. **Contextual Retrieval** — recalls relevant previous experiences during subsequent claim reviews.
4. **Human Feedback** — captures reviewer decisions and outcomes to enrich the memory system.
5. **Evidence-Aware Recommendations** — presents risks, evidence, exceptions, uncertainties, and recommended actions.

Instead of treating every claim as an isolated interaction, ClaimSense creates a continuous feedback loop.

<pre>
       REVIEW
          ↓
       REMEMBER
          ↓
        RECALL
          ↓
       REFLECT
          ↓
         ACT
          ↓
       FEEDBACK
          ↓
     FUTURE REVIEW
</pre>

The result is a prototype exploring how persistent AI memory can make operational decision-support systems more experience-aware.

---

# ✨ Key Features

| Feature | Description |
|---|---|
| Claim Intake | Capture payer, plan, procedure, and submitted documents. |
| Documentation Review | Identify potential missing documents and documentation gaps. |
| Risk Assessment | Display review status and risk level returned by the backend. |
| Evidence Visibility | Present evidence types, exceptions, and uncertainties. |
| Historical Intelligence | Retrieve relevant previous claim experiences. |
| Reviewer Feedback | Record reviewer decisions, denial reasons, and correction actions. |
| Persistent Memory | Retain contextual feedback using Vectorize Hindsight. |
| Memory Recall | Retrieve relevant experiences during subsequent claim reviews. |
| Retry Synchronization | Retry feedback records that have not synchronized successfully. |
| Human Oversight | Keep reviewers responsible for validating recommendations and making decisions. |

---

# 🧠 What Makes ClaimSense Different?

## Learning Through Hindsight

ClaimSense uses **Vectorize Hindsight** as its persistent memory layer.

A conventional AI assistant may analyse a claim and return an answer. However, without persistent memory, a subsequent interaction may not benefit from the experiences of previous reviews.

ClaimSense addresses this through a memory-driven workflow.

### The Hindsight Memory Lifecycle

<pre>
       ┌────────────────────┐
       │   REVIEW A CLAIM   │
       └─────────┬──────────┘
                 ↓
       ┌────────────────────┐
       │       RETAIN       │
       │ Store feedback and │
       │ relevant outcomes  │
       └─────────┬──────────┘
                 ↓
       ┌────────────────────┐
       │       RECALL       │
       │ Retrieve relevant  │
       │ historical memory  │
       └─────────┬──────────┘
                 ↓
       ┌────────────────────┐
       │      REFLECT       │
       │ Interpret patterns │
       │ and exceptions     │
       └─────────┬──────────┘
                 ↓
       ┌────────────────────┐
       │        ACT         │
       │ Support the next   │
       │ claim review       │
       └─────────┬──────────┘
                 ↓
       ┌────────────────────┐
       │      FEEDBACK      │
       │ Capture reviewer   │
       │ decisions/outcomes │
       └─────────┬──────────┘
                 │
                 └──────→ FUTURE REVIEWS
</pre>

### How Each Stage Works

**1. Retain**

Relevant reviewer feedback and claim experiences are submitted to Hindsight's persistent memory system.

**2. Recall**

When a subsequent claim is reviewed, the system can retrieve relevant historical experiences using the available claim context.

**3. Reflect**

The retrieved information can help identify recurring patterns, corrections, and exceptions. Historical observations are not automatically treated as universal policy requirements.

**4. Act**

Available historical context supports the review process and helps produce more informed recommendations.

**5. Feedback**

The reviewer evaluates the findings, records the decision and outcome, and contributes another experience to the memory lifecycle.

### Memory Synchronization and Reliability

ClaimSense also supports a retry mechanism for feedback records whose Hindsight synchronization has not completed successfully.

This is important because successfully recording feedback in the application database and successfully retaining it in persistent memory are two different operations.

The application exposes memory synchronization status so that these outcomes can be distinguished.

---

# 🏗️ System Architecture

ClaimSense follows a modular frontend-backend architecture with separate structured persistence and contextual memory layers.

```text
                  ┌─────────────────────────┐
                  │      HUMAN REVIEWER     │
                  └────────────┬────────────┘
                               │
                               ▼
                  ┌─────────────────────────┐
                  │     STREAMLIT UI        │
                  │                         │
                  │  Dashboard              │
                  │  New Claim              │
                  │  Review Results         │
                  │  Reviewer Feedback      │
                  └────────────┬────────────┘
                               │
                          REST API
                               │
                               ▼
                  ┌─────────────────────────┐
                  │      FASTAPI BACKEND    │
                  │                         │
                  │  Claim Processing       │
                  │  Review Orchestration   │
                  │  Evidence Analysis      │
                  │  Feedback Processing   │
                  └────────────┬────────────┘
                               │
               ┌───────────────┼────────────────┐
               │               │                │
               ▼               ▼                ▼
        ┌────────────┐  ┌──────────────┐  ┌─────────────┐
        │   SQLite   │  │  HINDSIGHT   │  │  AI / LLM   │
        │            │  │              │  │             │
        │ Structured │  │ Retain       │  │ Analysis    │
        │ Records    │  │ Recall       │  │ Reasoning   │
        │            │  │ Memory       │  │             │
        └────────────┘  └──────────────┘  └─────────────┘
               │               │                │
               └───────────────┼────────────────┘
                               │
                               ▼
                  ┌─────────────────────────┐
                  │    REVIEW RESPONSE      │
                  │                         │
                  │ Risk Assessment         │
                  │ Missing Documents       │
                  │ Historical Context      │
                  │ Recommendations         │
                  │ Uncertainty              │
                  └─────────────────────────┘
```

### Architectural Responsibilities

| Component | Responsibility |
|---|---|
| Streamlit | User interaction and frontend presentation |
| FastAPI | Backend APIs and claim review orchestration |
| SQLite | Structured application records |
| Vectorize Hindsight | Persistent contextual memory and retrieval |
| AI/LLM Layer | Claim analysis and reasoning |
| REST API | Communication between frontend and backend |

**Why separate SQLite and Hindsight?**

SQLite manages structured application records, while Hindsight provides the persistent contextual memory layer.

A database can preserve what happened. A memory system helps retrieve relevant experiences to inform what happens next.

This distinction is central to ClaimSense.

---

# ⚙️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Backend | FastAPI |
| API Communication | REST API, JSON, Requests |
| AI Memory | Vectorize Hindsight |
| Local Persistence | SQLite |
| Development Environment | Visual Studio Code |
| Version Control | Git and GitHub |
| Frontend Deployment | Streamlit Community Cloud |
| Backend Deployment | Render |

---

# 🔄 Application Workflow

### Step 1 — Submit a Claim

The user enters:

- Claim ID
- Payer
- Insurance plan
- Medical procedure
- Submitted document categories

### Step 2 — Process the Claim

The frontend sends the claim information to the FastAPI backend through a REST API request.

### Step 3 — Retrieve Historical Experiences

The review workflow can retrieve relevant contextual memories from Hindsight.

### Step 4 — Analyse and Evaluate

The backend processes the claim and available context to identify:

- Potential missing documents.
- Documentation gaps.
- Relevant evidence.
- Exceptions and uncertainties.
- Recommended actions.

### Step 5 — Display Review Results

The Streamlit frontend presents the actual backend response in a structured format.

### Step 6 — Record Reviewer Feedback

The reviewer evaluates the findings and records a decision and outcome.

### Step 7 — Retain Feedback

The backend saves the feedback record and attempts to retain the corresponding experience in Hindsight.

### Step 8 — Inform Future Reviews

Relevant retained experiences can be recalled during subsequent claim reviews.

This completes the continuous feedback cycle.

---

# 🖥️ Frontend Modules

The application is built using Streamlit and provides four main sections.

## 1. Dashboard

- Application overview.
- Navigation to claim review workflows.
- Access to the primary application modules.

## 2. New Claim

- Payer and plan information.
- Procedure details.
- Document checklist.
- Claim submission.

## 3. Review Results

- Claim ID and review ID.
- Review status and risk level.
- Missing documents.
- Potential documentation gaps.
- Evidence types.
- Historical cases and exceptions.
- Confidence and uncertainties.
- Recommended actions.

## 4. Reviewer Feedback

- Reviewer decisions.
- Claim outcomes.
- Denial reasons.
- Correction actions.
- Appeal results.
- Reviewer notes.
- Feedback submission.
- Hindsight memory status.
- Retry synchronization when applicable.

---

# 🔌 API Reference

### Base URL

**Production API**

```text
https://claimsense-wq9w.onrender.com/api/v1
```

### Available Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/claims/review` | Reviews a submitted claim and initiates the review workflow. |
| GET | `/claims/{claim_id}` | Retrieves stored claim details and review information. |
| POST | `/feedback` | Records reviewer feedback and initiates Hindsight retention. |
| POST | `/feedback/{feedback_id}/retry-sync` | Retries synchronization of an eligible feedback record with Hindsight. |

### Claim Review Request

Example request using synthetic information:

```json
{
  "claim_id": "TEST-001",
  "payer": "United Healthcare",
  "plan": "Standard PPO",
  "procedure": "MRI Brain",
  "documents_submitted": []
}
```

### Example Review Response

```json
{
  "claim_id": "TEST-001",
  "review_id": "REV-01A76C",
  "review_status": "needs_info",
  "risk_level": "high",
  "missing_documents": [
    "prior_auth",
    "clinical_notes",
    "itemized_bill"
  ],
  "evidence_types": [
    "policy_requirement"
  ],
  "historical_cases": [],
  "confidence": 0.78,
  "recommended_actions": [
    "Submit missing documents: prior_auth, clinical_notes, itemized_bill."
  ]
}
```

### Hindsight Memory Status

The feedback API returns a `memory_status` field.

| Status | Meaning |
|---|---|
| `stored` | Backend reports successful Hindsight retention. |
| `pending` | Feedback was recorded, but memory synchronization is pending. |
| `failed` | Hindsight synchronization failed. |

The retry-sync endpoint supports another synchronization attempt for eligible feedback records.

### API Documentation

Explore and test the API using interactive Swagger documentation:

https://claimsense-wq9w.onrender.com/docs

---

# 🚀 Getting Started

## Prerequisites

- Python 3.10 or later, subject to dependency compatibility.
- Git.
- Visual Studio Code (recommended).
- A running ClaimSense backend.
- Appropriate Hindsight configuration for backend memory operations.

## 1. Clone the Repository

```bash
git clone https://github.com/itsmouni0212/ClaimSense.git
cd ClaimSense
```

## 2. Create a Virtual Environment

**Windows**

```powershell
py -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 3. Install Frontend Dependencies

```bash
cd frontend
python -m pip install -r requirements.txt
```

## 4. Configure the Backend URL

The frontend uses the `API_BASE_URL` configuration.

For local development with a locally running backend:

```toml
API_BASE_URL = "http://localhost:8000/api/v1"
```

For the deployed backend:

```toml
API_BASE_URL = "https://claimsense-wq9w.onrender.com/api/v1"
```

Configure this through Streamlit secrets or the environment configuration supported by the frontend.

## 5. Configure Hindsight

Configure the backend environment variables:

```env
HINDSIGHT_API_URL=https://api.hindsight.vectorize.io
HINDSIGHT_API_KEY=your_hindsight_api_key
HINDSIGHT_BANK_ID=claimsense-memory
```

Use your own valid credentials. Never publish API keys.

Additional backend environment variables may be required for the AI provider and application configuration.

## 6. Run the Frontend

From the `frontend` directory:

```bash
streamlit run app.py
```

Open the local address displayed in the terminal, usually:

```text
http://localhost:8501
```

**Note:** The frontend and backend are separate components. Follow the backend repository's setup instructions to install its dependencies, configure its environment, and start the FastAPI application.

---

# 🌐 Live Deployment

ClaimSense uses separate hosting services for its application layers.

| Layer | Platform |
|---|---|
| Frontend | Streamlit Community Cloud |
| Backend | Render |
| Persistent Memory | Vectorize Hindsight Cloud |

### Try ClaimSense

**Live Application**

https://claimsensemounikacharitha.streamlit.app/

**Backend API Documentation**

https://claimsense-wq9w.onrender.com/docs

**Source Code**

https://github.com/itsmouni0212/ClaimSense

---

# 🧪 Testing and Validation

The deployed prototype has been tested across its primary application workflow.

| Test | Observed Result |
|---|---|
| Frontend deployment | Successful |
| Backend connectivity | Successful |
| Claim review API | HTTP 200 |
| Review results rendering | Successful |
| Reviewer feedback submission | Successful |
| Feedback database recording | Successful |
| Hindsight retention response | `stored` |
| Feedback synchronization retry | Implemented |

### Example Verified Feedback Response

The deployed application returned the following feedback response:

```json
{
  "message": "Feedback recorded",
  "id": 1,
  "claim_id": "CLM-49599603",
  "review_id": "REV-565F8F",
  "reviewer_decision": "warning_confirmed",
  "outcome_type": "rejected",
  "memory_status": "stored"
}
```

This confirms that the backend successfully recorded the feedback and reported successful Hindsight retention.

The actual usefulness of memory retrieval should be evaluated through subsequent relevant reviews and controlled memory-on versus memory-off comparisons.

---

# 🔐 Privacy and Security

Insurance and healthcare information can contain sensitive personal data.

ClaimSense is designed as a prototype and should be demonstrated using synthetic or appropriately anonymized information.

Our security principles include:

- Never commit real patient records or confidential insurance documents.
- Never expose API keys or authentication credentials.
- Keep sensitive environment files out of version control.
- Avoid storing personally identifiable information in persistent memory.
- Apply appropriate access controls and data protection measures before production deployment.
- Use appropriately governed data for evaluation and testing.

---

# ⚖️ Responsible AI and Human Oversight

ClaimSense is a **decision-support system, not an autonomous insurance adjudication platform.**

Its recommendations must be interpreted carefully.

- Historical denial patterns do not guarantee future rejection.
- Historical observations must not silently become universal policy rules.
- Policy requirements should be grounded in applicable, versioned policy sources.
- Exceptions and uncertainties should remain visible.
- Human reviewers retain responsibility for validating recommendations and making decisions.
- Confidence scores should not be interpreted as independently validated accuracy measurements.

ClaimSense does not guarantee claim approval, prevent every rejection, or replace qualified billing professionals.

---

# 🛠️ Future Scope

ClaimSense is designed to evolve beyond its current prototype.

Potential improvements include:

1. **Advanced Document Intelligence** — Extract and validate information from uploaded claim documents.
2. **Payer-Specific Policy Validation** — Improve verification against applicable payer and plan requirements.
3. **Enhanced Memory Relevance** — Improve contextual retrieval using payer, procedure, policy, and outcome similarity.
4. **Memory Evaluation** — Compare review performance with and without persistent memory.
5. **Evidence Provenance** — Improve traceability between recommendations, policy sources, and historical experiences.
6. **Reviewer Analytics** — Identify recurring documentation issues and review trends.
7. **Enterprise Integration** — Support secure integration with hospital billing workflows.
8. **Domain Validation** — Evaluate the system with qualified billing professionals and appropriately governed datasets.

---

# 👥 Team Innov8

ClaimSense was developed collaboratively through frontend engineering, backend development, AI integration, persistent memory architecture, and product design.

### Mounika Avuluri
**Frontend Development | UI/UX | API Integration**

- Developed and integrated the Streamlit frontend.
- Built the application dashboard and navigation.
- Implemented the claim intake and submission workflow.
- Integrated frontend API communication with the FastAPI backend.
- Developed the Review Results interface using actual backend responses.
- Implemented reviewer feedback submission and memory-status presentation.
- Integrated feedback synchronization retry functionality.
- Configured and deployed the frontend through Streamlit Community Cloud.
- Updated backend API configuration and deployment integration.
- Tested the deployed frontend-to-backend workflow.

**Primary focus:** Building the user-facing application and ensuring that backend intelligence is accessible through a functional, structured, and usable interface.

### Charitha Kongara
**Backend Development | AI Integration | Hindsight Memory**

- Developed the FastAPI backend and REST API endpoints.
- Implemented claim review processing and response generation.
- Worked on structured claim data handling and database persistence.
- Integrated Vectorize Hindsight for persistent memory retention and retrieval.
- Implemented reviewer feedback processing and memory-status handling.
- Worked on historical experience retrieval for subsequent claim reviews.
- Implemented feedback synchronization and retry functionality.
- Configured backend deployment and environment integration.
- Tested backend processing and memory-related operations.

**Primary focus:** Building the backend intelligence, claim-processing infrastructure, and persistent memory capabilities that power ClaimSense.

### Collaborative Contributions

Both contributors worked together on:

- Project ideation and problem definition.
- System architecture and workflow design.
- Frontend-backend integration.
- End-to-end application testing.
- Debugging deployment and API communication issues.
- Validating the Hindsight integration.
- Preparing the project for demonstration and submission.

**Team Innov8**

---

# 🙏 Acknowledgements

- **[Vectorize Hindsight](https://vectorize.io/)** — Persistent memory infrastructure for AI agents.
- **[Hindsight GitHub](https://github.com/vectorize-io/hindsight)** — Open-source memory technology.
- **[Streamlit](https://streamlit.io/)** — Interactive application development.
- **[FastAPI](https://fastapi.tiangolo.com/)** — High-performance Python backend framework.
- **[Python](https://www.python.org/)** — Core programming language.

---

# 💭 Why We Built ClaimSense

We believe that useful AI should do more than generate an answer and move on.

In real-world operational environments, experience matters.

A previous mistake can reveal a recurring problem. A reviewer correction can provide useful knowledge. An exception can prevent a system from applying a rule too broadly.

But that experience only becomes valuable when it can be retained, retrieved, interpreted, and used responsibly.

ClaimSense explores this idea in insurance claim review.

By combining structured claim processing, AI-assisted analysis, persistent Hindsight memory, and human feedback, we aim to demonstrate a more experience-aware approach to intelligent decision support.

**Every reviewed claim can become a learning opportunity. Every relevant experience can inform the next review.**

---

<p align="center">

# ClaimSense 🏥

### Review Smarter. Remember Better. Improve Continuously.

**Built by Team Innov8**

*Mounika Avuluri · Charitha Kongara*

</p>
