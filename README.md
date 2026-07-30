# Dōki AI (同期 AI)

> **Dōki AI (同期 AI): An Autonomous Multi-Agent Placement Intelligence Platform**  
> *Built for Computer Science & Engineering Candidates preparing for Campus Placements.*

---

## 🌟 Vision & Overview

**Dōki AI (同期 AI)** is an enterprise-grade **Autonomous Multi-Agent Placement Intelligence Platform**.

Unlike static LeetCode question banks or generic linear prompt chains, Dōki AI operates as a **True Multi-Agent System**:
- **Interview Orchestrator Agent ("The Brain")**: Evaluates candidate performance, adjusts difficulty dynamically (Easy $\leftrightarrow$ Medium $\leftrightarrow$ Hard), and controls state machine transitions.
- **10 Autonomous Worker Agents**: Specialized reasoning units (`ResumeAnalyzer`, `AtsAnalyzer`, `RoleRequirement`, `QuestionGenerator`, `ConceptEvaluator`, `CodingEvaluator`, `CommunicationEvaluator`, `SkillGapAnalyzer`, `PlacementPredictor`, `CareerCoach`) collaborating through shared graph memory.
- **Zero Direct Worker Coupling**: Worker agents communicate exclusively by reading and updating the centralized **Interview State** graph.
- **Confidence & Self-Reflection**: Every agent response outputs a `confidence` score ($0.0 \text{ to } 1.0$) and self-reflection reasoning.
- **Placement Readiness Score**: Produces an overall readiness score ($0\text{--}100$), estimated placement probability %, category scorecards across 6 evaluation dimensions, and a 7-day personalized revision roadmap.

---

## 🏛️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            WEB APPLICATION CLIENT                           │
│  Next.js 15 (React 19) • TailwindCSS • Monaco Code Editor • AI OS Theme     │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ REST APIs
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     FastAPI Integration API Gateway (v1)                    │
│   POST /auth/register    |  POST /auth/login    |  GET /auth/me             │
│   POST /interview/start  |  POST /interview/answer  |  GET /report/{id}     │
│   GET /dashboard/analytics                                                  │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ State Machine Trigger
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    Interview Orchestrator Agent ("The Brain")               │
│  • Dynamic Planning  • Confidence Gating  • Adaptive Difficulty Scaling    │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ Centralized Graph State
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                       10 Autonomous Worker Agents                           │
│  Resume Analyzer • ATS Checker • Role Requirement • Question Generator     │
│  Concept Evaluator • Coding Evaluator • Communication Evaluator            │
│  Skill Gap Analyzer • Placement Predictor • Career Coach                   │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ LLM Adapter Mode
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Gemini 2.5 Flash API Provider                        │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔌 API Specification & Contracts

The backend exposes clean OpenAPI REST endpoints at `/api/v1`:

### 1. `POST /api/v1/auth/register`
Registers a new candidate account and returns JWT access & refresh tokens.

### 2. `POST /api/v1/auth/login`
Authenticates credentials and returns JWT bearer token pair.

### 3. `POST /api/v1/interview/start`
Initializes a 5-round adaptive technical interview drive.

### 4. `POST /api/v1/interview/answer`
Submits candidate answer/code, triggers agent evaluations, and retrieves next question.

### 5. `GET /api/v1/report/{session_id}`
Outputs the structured Placement Skill Gap Report with placement probability % and 7-day revision plan.

### 6. `GET /api/v1/dashboard/analytics`
Outputs user placement readiness trends, radar metrics, and skill heatmaps.

---

## 🗄️ Database Schema & ORM

Powered by SQLAlchemy 2.0 Async ORM supporting PostgreSQL 16 (and SQLite Async for local development):
- **`users`**: Candidate accounts, password hashes, college metadata.
- **`resumes`**: Raw resume text, ATS score, parsed skills, missing keywords.
- **`interview_sessions`**: Session state, role, level, current round, overall score.
- **`interview_questions`**: Questions asked per round, topic, difficulty.
- **`interview_answers`**: Candidate answers, code submissions, 6-dimension evaluation scores.
- **`skill_gaps`**: Critical technical weaknesses and actionable recommendations.
- **`interview_analytics`**: Aggregated performance metrics and timelines.

---

## 🚀 Quick Start (Local Setup Guide)

### Prerequisites
- Python 3.11+
- Node.js 18+
- Docker & Docker Compose (Optional)

### 1. Backend Service (`apps/api`)
```bash
cd apps/api
pip install -r requirements.txt
python seed_data.py
uvicorn app.main:app --reload --port 8000
```
Swagger OpenAPI Docs: [http://localhost:8000/docs](http://localhost:8000/docs)

### 2. Web Frontend (`apps/web`)
```bash
cd apps/web
npm install
npm run dev
```
Web App: [http://localhost:3000](http://localhost:3000)

### 3. Docker Compose (Multi-Container Run)
To run backend, frontend, PostgreSQL 16, and Redis 7 simultaneously:
```bash
docker-compose up --build
```

---

## 📚 Complete Specification & Constitution Hub
All governance files, Clean Architecture rules, and technical specifications are documented under `Doki-AI-Spec/`:
- [Specification README Hub](file:///e:/Projects/Doki%20AI%281%29/Doki-AI-Spec/docs/README.md)
- [Interview Orchestrator Spec](file:///e:/Projects/Doki%20AI%281%29/Doki-AI-Spec/docs/ORCHESTRATOR.md)
- [Worker Agent Contracts](file:///e:/Projects/Doki%20AI%281%29/Doki-AI-Spec/docs/AGENT_CONTRACTS.md)
- [Shared Interview State Spec](file:///e:/Projects/Doki%20AI%281%29/Doki-AI-Spec/docs/INTERVIEW_STATE.md)
- [Dynamic State Machine Spec](file:///e:/Projects/Doki%20AI%281%29/Doki-AI-Spec/docs/STATE_MACHINE.md)
- [Event System Spec](file:///e:/Projects/Doki%20AI%281%29/Doki-AI-Spec/docs/EVENT_SYSTEM.md)
- [4-Tier Memory Architecture](file:///e:/Projects/Doki%20AI%281%29/Doki-AI-Spec/docs/MEMORY_ARCHITECTURE.md)
- [Zero-Coupling Inter-Agent Protocol](file:///e:/Projects/Doki%20AI%281%29/Doki-AI-Spec/docs/AGENT_COMMUNICATION.md)

---

## ⚖️ License & Contributions
Built as an open-source Autonomous Multi-Agent Placement Intelligence Platform.
#   D o k i A I  
 