# Rubric-Grounded Essay Feedback with Evidence Citation

**An intelligent, rubric-driven essay evaluation platform that generates structured feedback, connects assessment decisions to supporting evidence, and enables transparent faculty review.**

---

## Overview

Rubric-Grounded Essay Feedback with Evidence Citation is a full-stack educational assessment platform designed to improve the transparency, consistency, and efficiency of essay evaluation.

The platform evaluates student essays against structured assessment rubrics, identifies relevant passages from submitted documents, and generates criterion-wise feedback supported by traceable evidence citations.

Unlike conventional automated essay-scoring systems that primarily focus on numerical scores, this project emphasizes explainable evaluation by connecting assessment results to specific sections of the original essay.

The application also provides student, faculty, and administrator workflows for managing courses, submitting essays, creating rubrics, evaluating submissions, and reviewing assessment results.

## Key Features

### 1. Intelligent Essay Evaluation
- Rubric-based essay assessment.
- AI-powered evaluation using configurable LLM integration.
- Criterion-wise scoring and structured feedback.
- Evidence-grounded evaluation results.
- Support for evaluation result tracking.

### 2. Evidence Citation and Explainability
- Identifies relevant passages from submitted essays.
- Connects evaluation feedback with supporting evidence.
- Maintains document offsets and page-level references.
- Supports citation verification.
- Improves transparency and traceability of assessment decisions.

### 3. Document Processing
- PDF, DOCX, and TXT document extraction in the authenticated workflow.
- Text normalization and document preprocessing.
- Essay chunking and passage alignment.
- Page-level metadata for PDF documents.
- Optional OCR support using Microsoft TrOCR for scanned documents.
- Configurable upload and extracted-text limits.

### 4. Rubric Management
- Faculty-managed assessment rubrics.
- Criterion-wise scoring configuration.
- Weighted assessment criteria.
- Rubric version management.
- Draft and published rubric workflows.
- Immutable published rubric versions.

### 5. Authentication and Role-Based Access
- Student, faculty, and administrator roles.
- Secure user authentication.
- Argon2id password hashing.
- JWT-based access tokens.
- HttpOnly refresh-token cookies.
- Refresh-token rotation and revocation.
- Role-protected API endpoints.

### 6. Faculty Review System
- Course-scoped faculty review queue.
- Review and validation of AI-generated evaluations.
- Faculty score adjustments.
- Review notes and decision tracking.
- Evaluation approval and change-request workflows.
- Review history and audit events.

### 7. Full-Stack Application
- Interactive React frontend.
- RESTful FastAPI backend.
- PostgreSQL database integration.
- Database schema migrations using Alembic.
- Docker Compose configuration for PostgreSQL and Redis.
- Modular backend and frontend architecture.

---

## Problem Statement

Traditional essay evaluation is time-consuming and often requires substantial manual effort from educators.

Conventional automated assessment systems may provide scores without clearly explaining the reasoning behind individual assessment decisions.

This creates several challenges:

- Lack of transparency in automated scoring.
- Difficulty identifying weaknesses in individual assessment criteria.
- Limited traceability between feedback and original essay content.
- Inconsistent evaluation across multiple submissions.
- Significant faculty workload during assessment and review.

This project addresses these challenges through rubric-grounded evaluation, evidence-based feedback, structured scoring, and human-in-the-loop faculty validation.

## System Architecture

The application follows a modular frontend-backend architecture.

```text
                 Student / Faculty / Admin
                           |
                           v
                  React + TypeScript
                     Frontend
                           |
                           v
                    FastAPI Backend
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
        Authentication   Document     Rubric
        & Authorization  Processing   Management
             |             |             |
             |             v             |
             |       Text Extraction     |
             |       OCR / Chunking      |
             |       Text Alignment      |
             |             |             |
             +-------------+-------------+
                           |
                           v
                    Essay Evaluation
                           |
                           v
                   Configurable LLM
                     Integration
                           |
                           v
                 Evidence Identification
                           |
                           v
                 Structured Feedback
                   & Criterion Scores
                           |
                           v
                    Faculty Review
                           |
                           v
                  Evaluation Results
                           |
                           v
                      PostgreSQL
```

## Evaluation Workflow

1. **User Authentication:** Students, faculty, and administrators access the application through role-based authentication.

2. **Essay Submission:** Students upload their essays through the application interface.

3. **Document Processing:** The backend validates uploaded documents and extracts their textual content.

4. **Text Preprocessing:** Extracted content is normalized, divided into manageable passages, and aligned with the original document.

5. **Rubric Selection:** The evaluation process uses a published rubric version containing predefined assessment criteria and scoring weights.

6. **AI Evaluation:** The configured LLM provider evaluates the essay against the rubric criteria.

7. **Evidence Identification:** Relevant essay passages are associated with evaluation results to provide supporting evidence.

8. **Feedback Generation:** The system produces structured criterion-wise scores and feedback.

9. **Faculty Review:** Faculty members can review evaluations, modify scores, add notes, and approve or request changes.

10. **Result Presentation:** Students and authorized faculty members can access evaluation results according to their permissions.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python, TypeScript, JavaScript |
| Backend Framework | FastAPI |
| Frontend Framework | React |
| Build Tool | Vite |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Database Migrations | Alembic |
| AI Integration | OpenAI API |
| LLM Configuration | GPT-4o-mini (default configuration) |
| Document Processing | PyMuPDF, python-docx |
| OCR | Microsoft TrOCR |
| Authentication | JWT, Argon2id |
| API Communication | REST API, Axios |
| Frontend Styling | Tailwind CSS |
| Testing | Pytest, Vitest |
| Containerization | Docker, Docker Compose |
| Additional Services | Redis |

---

## Project Structure

```text
Rubric-Grounded-Essay-Feedback-with-Evidence-Citation/
│
├── backend/
│   ├── alembic/
│   │   └── versions/
│   │       └── Database migration files
│   │
│   ├── app/
│   │   ├── api/
│   │   │   └── v1/
│   │   │       ├── admin.py
│   │   │       ├── auth.py
│   │   │       ├── courses.py
│   │   │       ├── demo.py
│   │   │       ├── essays.py
│   │   │       ├── evaluations.py
│   │   │       ├── reviews.py
│   │   │       ├── rubrics.py
│   │   │       └── users.py
│   │   │
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── security.py
│   │   │   └── rate_limit.py
│   │   │
│   │   ├── db/
│   │   │   └── models/
│   │   │
│   │   ├── schemas/
│   │   │
│   │   ├── scripts/
│   │   │
│   │   ├── services/
│   │   │   ├── documents/
│   │   │   ├── llm/
│   │   │   ├── auth.py
│   │   │   ├── evidence.py
│   │   │   ├── evaluations.py
│   │   │   └── rubrics.py
│   │   │
│   │   └── main.py
│   │
│   ├── tests/
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   └── README.md
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── auth/
│   │   │   ├── demo/
│   │   │   ├── faculty/
│   │   │   └── student/
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   ├── package.json
│   └── vite.config.ts
│
├── data/
├── docs/
├── infra/
├── testdata/
│
├── .env.example
├── docker-compose.yml
└── README.md
```

---

## Installation and Setup

### Prerequisites

Install the following tools before running the project:

- Python 3.11 or higher
- Node.js and npm
- PostgreSQL 16 (or compatible version)
- Git
- Docker Desktop (optional)
- OpenAI API key for LLM-based evaluation

### 1. Clone the Repository

```bash
git clone https://github.com/ShivamRawat-Hqlive/Rubric-Grounded-Essay-Feedback-with-Evidence-Citation.git

cd Rubric-Grounded-Essay-Feedback-with-Evidence-Citation
```

### 2. Configure Environment Variables

Create a local environment file:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the required environment variables:

```env
# PostgreSQL
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=essay
POSTGRES_PASSWORD=your_database_password
POSTGRES_DB=essay_eval

# JWT Authentication
JWT_SECRET_KEY=your_random_secret_of_at_least_32_bytes
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=7
REFRESH_COOKIE_SECURE=false

# LLM Configuration
LLM_PROVIDER=openai
OPENAI_API_KEY=your_openai_api_key
OPENAI_CHAT_MODEL=gpt-4o-mini

# Application Settings
MAX_UPLOAD_MB=10
MAX_EXTRACTED_CHARS=500000
MAX_EVALUATION_CHARS=30000

# OCR Configuration
OCR_ENABLED=false
OCR_PROVIDER=trocr
OCR_MODEL_ID=microsoft/trocr-base-handwritten
OCR_DEVICE=cpu
```

**Important:** Never commit your `.env` file, database passwords, JWT secrets, or API keys to GitHub.

### 3. Start PostgreSQL and Redis

The repository includes Docker Compose configuration for PostgreSQL and Redis.

```bash
docker compose up -d
```

Check the running containers:

```bash
docker compose ps
```

The database credentials in `.env` are used when initializing a new PostgreSQL Docker volume. They do not automatically change credentials in an existing local PostgreSQL installation.

### 4. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

For Linux/macOS:

```bash
source .venv/bin/activate
```

Install backend dependencies:

```bash
pip install -r requirements-dev.txt
```

Run database migrations:

```bash
python -m alembic upgrade head
```

Create the initial administrator account:

```bash
python -m app.scripts.create_admin
```

Optionally create missing student, faculty, and administrator accounts:

```bash
python -m app.scripts.seed
```

Start the FastAPI server:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend server:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

Health check:

```text
http://127.0.0.1:8000/health
```

### 5. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend application:

```text
http://localhost:5173
```

The Vite development server proxies API and health-check requests to the local FastAPI backend.

---

## API Capabilities

The backend exposes REST endpoints organized by application functionality.

| Module | Functionality |
|---|---|
| Authentication | Registration, login, logout, token refresh |
| Users | User profile and account management |
| Administration | User administration and role provisioning |
| Courses | Course creation, enrollment, and access |
| Essays | Essay upload, retrieval, and text extraction |
| Rubrics | Rubric creation, editing, versioning, and publishing |
| Evaluations | AI-based essay evaluation and result retrieval |
| Faculty Reviews | Review queue, score adjustments, notes, and decisions |
| Demo | Local demonstration and evaluation workflows |

Explore the interactive API documentation after starting the backend:

`http://127.0.0.1:8000/docs`

---

## Security and Data Management

The backend implements several security and data-handling measures:

- Password hashing using Argon2id.
- JWT-based access authentication.
- Secure refresh-token rotation and revocation.
- HttpOnly refresh-token cookies.
- Role-based endpoint authorization.
- Course-level access restrictions.
- File-type and document validation.
- Configurable upload-size restrictions.
- Protection against unauthorized essay access.
- Database migrations for schema management.

---

## Testing

The repository includes backend and frontend tests.

### Backend Tests

From the `backend` directory:

```bash
pytest
```

### Frontend Tests

From the `frontend` directory:

```bash
npm test
```

### Frontend Production Build

```bash
npm run build
```

---

## Current Implementation Notes

The repository contains both an unauthenticated local demonstration workflow and authenticated application workflows.

- The local demo uses an in-memory evaluation workflow and does not represent persistent production evaluation.
- The authenticated evaluation workflow integrates a configurable LLM provider and requires the appropriate API configuration.
- The default LLM configuration uses OpenAI's GPT-4o-mini model.
- Optional OCR is disabled by default and requires additional dependencies.
- Docker Compose currently provides PostgreSQL and Redis services; the frontend and backend are started separately during local development.

This distinction is important when evaluating the application's capabilities and deployment readiness.

---

## Future Enhancements

Potential areas for further development include:

- Advanced Retrieval-Augmented Generation (RAG) for evidence retrieval.
- Semantic search using text embeddings.
- Improved evidence relevance and citation verification.
- Evaluation quality benchmarking against human assessments.
- Advanced document understanding for complex academic documents.
- Asynchronous evaluation processing and scalable background workers.
- Enhanced analytics dashboards for students and faculty.
- Production deployment, monitoring, and observability.

---

## Skills Demonstrated

- Python Backend Development
- Full-Stack Application Development
- FastAPI and REST API Development
- React and TypeScript
- Large Language Model Integration
- AI-Assisted Evaluation Systems
- Prompt Engineering
- Evidence-Based Feedback Generation
- Document Processing and OCR
- PostgreSQL and SQLAlchemy
- Authentication and Authorization
- Database Design and Migrations
- Docker and Application Configuration
- Software Testing and Debugging

---

## Author

**Shivam Rawat**

B.Tech – Computer Science and Engineering

- GitHub: https://github.com/ShivamRawat-Hqlive
- LinkedIn: https://www.linkedin.com/in/shivam-rawat-95a71b175/

---

## Support

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

**License:** Refer to the repository for licensing information.
