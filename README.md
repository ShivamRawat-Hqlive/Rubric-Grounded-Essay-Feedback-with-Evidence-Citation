
# Rubric-Grounded Essay Feedback with Evidence Citation

An evidence-grounded essay evaluation platform that analyzes student essays against predefined rubrics, identifies supporting evidence, and generates structured feedback with traceable citations.

## Overview

Rubric-Grounded Essay Feedback with Evidence Citation is a full-stack application designed to make essay evaluation more structured, transparent, and consistent.

The platform evaluates submitted essays using rubric-based criteria, identifies relevant evidence from the submitted content, and presents criterion-wise feedback to support student improvement and faculty review.

Unlike conventional essay-scoring systems that provide only an overall score, this project emphasizes explainability by connecting evaluation feedback to specific evidence in the essay.

## Key Features

- **Rubric-Based Evaluation:** Evaluates essays against predefined assessment criteria.
- **Evidence-Based Feedback:** Connects feedback to relevant passages in the submitted essay.
- **Citation Support:** Provides traceable evidence references for evaluation decisions.
- **Structured Scoring:** Organizes assessment results criterion by criterion.
- **Document Processing:** Supports essay submission and text extraction workflows.
- **Faculty Review:** Provides workflows for reviewing and validating assessment results.
- **REST API:** Uses FastAPI to expose backend application functionality.
- **Interactive Interface:** Provides a React and TypeScript frontend.
- **Docker Support:** Includes Docker Compose configuration for application setup.
- **Modular Architecture:** Separates frontend, backend, documentation, infrastructure, and test data.

## Problem Statement

Traditional essay evaluation can be time-consuming and inconsistent, particularly when evaluating large numbers of student submissions.

Additionally, feedback that only provides numerical scores does not adequately explain why a particular score was assigned.

This project addresses these challenges through a rubric-grounded evaluation workflow that emphasizes:

1. Transparent evaluation criteria.
2. Evidence-supported feedback.
3. Traceability between essay content and assessment decisions.
4. Structured evaluation results.
5. Faculty review and validation.

## System Architecture

The application follows a frontend-backend architecture.

```text
                Student / Faculty
                       |
                       v
             React + TypeScript UI
                       |
                       v
                 FastAPI Backend
                       |
             +---------+---------+
             |         |         |
             v         v         v
         Document   Rubric    Evaluation
         Processing Criteria   Engine
             |         |         |
             +---------+---------+
                       |
                       v
             Evidence Identification
                       |
                       v
              Feedback Generation
                       |
                       v
              Structured Results
                       |
                       v
                Faculty Review
```

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Frontend | React, TypeScript |
| API Architecture | REST API |
| Containerization | Docker, Docker Compose |
| Configuration | Environment Variables |
| Testing | Project Test Data and Test Workflows |
| Documentation | Markdown |

## Project Structure

```text
Rubric-Grounded-Essay-Feedback-with-Evidence-Citation/
│
├── backend/
│   └── Backend application and evaluation logic
│
├── frontend/
│   └── React and TypeScript application
│
├── data/
│   └── files/
│
├── docs/
│   └── Project documentation
│
├── infra/
│   └── Infrastructure configuration
│
├── testdata/
│   └── Testing datasets and sample inputs
│
├── .env.example
├── docker-compose.yml
└── README.md
```

## Evaluation Workflow

The application follows a structured essay evaluation process:

**Step 1: Essay Submission**

Students submit an essay through the application interface.

**Step 2: Document Processing**

The backend processes the submitted document and extracts the essay content.

**Step 3: Rubric Selection**

The evaluation process uses predefined rubric criteria to assess the essay.

**Step 4: Evidence Identification**

Relevant passages from the essay are identified to support individual evaluation criteria.

**Step 5: Feedback Generation**

The system generates structured, criterion-wise feedback based on the evaluation process.

**Step 6: Faculty Review**

Faculty members can review the evaluation results and supporting evidence.

## Installation and Setup

### Prerequisites

Make sure you have the following installed:

- Python 3.10+
- Node.js and npm
- Git
- Docker and Docker Compose (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/ShivamRawat-Hqlive/Rubric-Grounded-Essay-Feedback-with-Evidence-Citation.git

cd Rubric-Grounded-Essay-Feedback-with-Evidence-Citation
```

### 2. Configure Environment Variables

Create your environment configuration using the provided example:

```bash
cp .env.example .env
```

Update the environment variables according to your local setup.

### 3. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on Linux/macOS:

```bash
source venv/bin/activate
```

Install the dependencies using the project's dependency file:

```bash
pip install -r requirements.txt
```

Start the FastAPI server using the appropriate application entry point:

```bash
uvicorn main:app --reload
```

API documentation (when the server is running):

```text
http://127.0.0.1:8000/docs
```

### 4. Frontend Setup

Open a new terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local frontend URL displayed in your terminal.

### 5. Docker Setup (Optional)

From the project root directory:

```bash
docker compose up --build
```

To stop the containers:

```bash
docker compose down
```

Note: Adjust the application entry point, dependency installation commands, and service configuration if they differ from the actual repository implementation.

## API Documentation

The backend uses FastAPI to expose application functionality through REST endpoints.

Interactive API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

The API supports the application's essay processing and evaluation workflows. Refer to the backend implementation for the actual endpoint definitions and request schemas.

## Key Technical Concepts

This project demonstrates practical application of:

- Full-stack application development
- Python backend development
- REST API development
- Document processing
- Rubric-based assessment
- Evidence extraction and traceability
- Structured feedback generation
- Frontend-backend integration
- Docker-based application deployment
- Software modularity and maintainability

## Current Implementation and Limitations

The current simplified demonstration uses deterministic, rule-based heuristics for evaluation rather than an integrated LLM-based evaluation pipeline.

Therefore, the demonstration should not be interpreted as a production-ready AI essay evaluator.

Potential future enhancements include:

- Integration with Large Language Models (LLMs).
- Retrieval-Augmented Generation (RAG) for evidence-grounded feedback.
- Semantic similarity using text embeddings.
- Advanced document understanding.
- Automated evaluation quality measurement.
- Human-in-the-loop evaluation and feedback validation.
- Persistent storage for essays, rubrics, and assessment history.
- Authentication and role-based access control.

## Future Scope

The project can be extended into a more advanced AI-powered educational assessment platform through:

1. LLM-based rubric interpretation and feedback generation.
2. Embedding-based semantic evidence retrieval.
3. RAG pipelines for grounding feedback in source documents.
4. Improved citation accuracy and evidence verification.
5. Evaluation consistency and reliability testing.
6. Scalable deployment and monitoring.

## Learning Outcomes

Through this project, the implementation explores:

- Building full-stack applications using Python and React.
- Designing RESTful backend services using FastAPI.
- Processing and evaluating text documents.
- Structuring assessment workflows around predefined rubrics.
- Connecting feedback to traceable evidence.
- Organizing modular application components.
- Configuring and running applications using Docker.

## Author

**Shivam Rawat**

B.Tech – Computer Science and Engineering

GitHub: [ShivamRawat-Hqlive](https://github.com/ShivamRawat-Hqlive)

LinkedIn: [Shivam Rawat](https://www.linkedin.com/in/shivam-rawat-95a71b175/)

---

If you find this project useful, consider giving the repository a ⭐ on GitHub.

**License:** Refer to the repository for licensing information.
