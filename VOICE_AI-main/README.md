# 🚀 Voice AI — AI-Powered Interactive Voice Lab Assistant Platform

An intelligent, autonomous voice-enabled AI learning & evaluation platform that streamlines interactive programming labs, dynamic viva evaluation, real-time speech interaction, and student performance metrics.

---

## 📑 Table of Contents
- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
  - [Environment Configuration](#environment-configuration)
- [Usage Guide](#-usage-guide)
- [GitHub Push Instructions](#-pushing-to-github)

---

## 🌟 Overview
**Voice AI (Voice Lab Assistant)** transforms traditional lab sessions and viva evaluations into interactive, autonomous AI workflows. Powered by Google Gemini LLM, Faster-Whisper Speech-to-Text (STT), Edge-TTS for audio synthesis, and dynamic session evaluation engines, the platform assists educators and students with real-time lab guidance, automated viva scoring, and latency-tracked performance analytics.

---

## ✨ Key Features
- 🎙️ **Real-Time Voice & Text Interaction**: Supports speech-to-text input via Faster-Whisper and text-to-speech voice playback using Edge-TTS.
- 🧪 **Experiment-Aware Assistant Mode**: Guided AI assistant tailored for specific programming lab experiments with context retention.
- 📝 **AI Viva Evaluator Engine**: Generates dynamic viva questions on the fly, evaluates student responses, and computes automated viva scores.
- 🔒 **Authentication & RBAC**: Multi-role authentication for Students and Staff with JWT and optional Google OAuth integration.
- 📊 **Staff Analytics & Dashboard**: Real-time dashboard for managing lab experiments, viewing student scores, and monitoring latency metrics.
- 🧠 **Memory & State Tracking**: Maintains student session history, performance logs, and interaction records across viva sessions.
- 💻 **Responsive Web Interface**: Modern dashboard built with React, React Router, and Tailwind CSS for interactive student and staff management.

---

## 🤖 System Architecture

```text
                               ┌────────────────────────┐
                               │     FastAPI Server     │
                               └───────────┬────────────┘
                                           │
         ┌─────────────────────────────────┼─────────────────────────────────┐
         │                                 │                                 │
         ▼                                 ▼                                 ▼
┌───────────────────┐            ┌───────────────────┐            ┌───────────────────┐
│ Voice & Audio     │            │  Gemini LLM &     │            │ Student & Staff   │
│ Service (STT/TTS) │            │ Assistant Engine  │            │   Auth Service    │
│ (Whisper & Edge)  │            │ (Context & Viva)  │            │ (JWT & OAuth)     │
└────────┬──────────┘            └─────────┬─────────┘            └─────────┬─────────┘
         │                                 │                                │
         └─────────────────────────────────┼────────────────────────────────┘
                                           │
         ┌─────────────────────────────────┼─────────────────────────────────┐
         ▼                                 ▼                                 ▼
┌───────────────────┐            ┌───────────────────┐            ┌───────────────────┐
│ Viva Evaluation   │            │ Memory & Metrics  │            │ Database Layer    │
│ & Scoring Engine  │            │ Tracker           │            │ (SQLite / Postgres│
│ (Dynamic Viva)    │            │ (Latency & Logs)  │            │  via SQLAlchemy)  │
└───────────────────┘            └───────────────────┘            └───────────────────┘
```

---

## 🛠️ Tech Stack

### Backend
- **Framework**: FastAPI (Python 3.10+)
- **LLM Integration**: Google GenAI (`gemini-2.5-flash`)
- **Speech Recognition (STT)**: Faster-Whisper
- **Voice Synthesis (TTS)**: Edge-TTS, SoundFile, NumPy
- **Database & ORM**: SQLAlchemy, Alembic, SQLite / PostgreSQL
- **Security & Auth**: Python-JOSE (JWT), Passlib (Bcrypt), Google Auth

### Frontend
- **Framework**: React 19 (via `react-scripts`)
- **Styling**: Tailwind CSS, PostCSS, Autoprefixer
- **Routing**: React Router DOM (v7)
- **Authentication**: `@react-oauth/google`
- **HTTP & Utilities**: Fetch API, Web Vitals

---

## 📁 Project Structure

```text
VOICE_AI/
├── .gitignore                     # Git ignore rules for Python, Node, DBs & Keys
├── README.md                      # Project documentation
│
├── backend/                       # FastAPI backend server
│   ├── .env                       # Environment configuration
│   ├── requirements.txt           # Python dependencies
│   ├── auth.py                    # JWT & Auth utilities
│   ├── config.py                  # Environment & app config
│   ├── db.py                      # Database connection setup
│   ├── gemini_service.py          # Gemini AI API wrapper & prompt handling
│   ├── llm_handler.py             # LLM session & memory handler
│   ├── main.py                    # FastAPI entrypoint & REST endpoints
│   ├── memory_manager.py          # Chat memory & context state manager
│   ├── metrics.py                 # Latency & performance tracking
│   ├── models.py                  # SQLAlchemy database schemas
│   ├── schemas.py                 # Pydantic request/response schemas
│   ├── seed_data.py               # Database initial seed script
│   ├── stt_service.py             # Faster-Whisper Speech-to-Text service
│   ├── tools.py                   # Helper tools & utilities
│   ├── tts_service.py             # Edge-TTS Text-to-Speech service
│   └── outputs/                   # Audio output cache directory
│
├── frontend/                      # React frontend application
│   ├── package.json               # Node dependencies and scripts
│   ├── tailwind.config.js         # Tailwind configuration
│   ├── public/                    # Static assets & index.html
│   └── src/
│       ├── App.js                 # Main App component & routes
│       ├── index.css              # Global styles & Tailwind directives
│       ├── api.js                 # API request helpers
│       ├── components/            # Reusable UI components
│       │   └── SharedUI.js
│       └── pages/                 # Portal views
│           ├── LoginPage.js       # Authentication view
│           ├── StudentPortal.js   # Student dashboard & viva assistant
│           └── StaffPortal.js     # Staff dashboard & experiment management
│
└── experiments/                   # Lab experiment definition files
```

---

## ⚡ Getting Started

### Prerequisites
- **Python**: 3.10 or higher
- **Node.js**: 18.x or higher
- **npm** or **yarn**
- **Git**

### 🐍 Backend Setup

Navigate to the backend directory:
```bash
cd backend
```

Create and activate a virtual environment:

```powershell
# Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1

# Linux / macOS
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:
```bash
pip install -r requirements.txt
```

Configure environment variables in `backend/.env`:
```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash
DATABASE_URL=sqlite:///./voice_lab.db
JWT_SECRET=your_long_random_secret
GOOGLE_CLIENT_ID=your_google_client_id
```

Start the backend server:
```bash
uvicorn main:app --reload --port 8000
```
- Backend server running at: `http://localhost:8000`
- API Swagger Docs available at: `http://localhost:8000/docs`

### ⚛️ Frontend Setup

Open a new terminal and navigate to the frontend directory:
```bash
cd frontend
```

Install dependencies:
```bash
npm install
```

Start the development server:
```bash
npm start
```
- Frontend running at: `http://localhost:3000`

---

## ⚙️ Environment Configuration

Create a `.env` file in the `backend/` directory based on required variables:

| Variable | Description | Example / Default |
| --- | --- | --- |
| `GEMINI_API_KEY` | API key for Google Gemini provider | `your_gemini_api_key` |
| `GEMINI_MODEL` | Gemini LLM model version | `gemini-2.5-flash` |
| `DATABASE_URL` | SQL database connection URI | `sqlite:///./voice_lab.db` |
| `JWT_SECRET` | Secret key used for signing JWT tokens | `random_secret_string` |
| `GOOGLE_CLIENT_ID` | Google OAuth Client ID for OAuth login | `your_google_client_id` |

---

## 📖 Usage Guide

1. **Student Portal**:
   - Log in using credentials or Google Sign-In.
   - Select an active lab experiment to start guided learning or viva evaluation.
   - Interact via voice recording or text to answer viva questions.
   - Listen to instant audio playback of AI responses.

2. **Staff Portal**:
   - Access staff dashboard to view student progress and viva scores.
   - Create, edit, or delete lab experiments.
   - Monitor system response latency and student evaluation logs.

---

## 🚀 Pushing to GitHub

Follow these steps to initialize and push this project to your GitHub repository:

### Step 1: Create a New Repository on GitHub
1. Go to [github.com/new](https://github.com/new).
2. Enter repository name (e.g., `VoiceAI` or `Voice_Lab_Assistant`).
3. Set the repository to Public or Private.
4. Do not check "Initialize with README", ".gitignore", or "license".
5. Click **Create repository**.
6. Copy the repository URL (e.g., `https://github.com/vishnuu-dharan/VoiceAI.git`).

### Step 2: Initialize Git and Push from Local Terminal
Run the following commands in the project root directory:

```bash
# 1. Initialize git repository
git init

# 2. Check status to ensure .env and database files are ignored
git status

# 3. Add all files to staging
git add .

# 4. Commit files
git commit -m "feat: initial commit with Voice AI platform"

# 5. Rename branch to main
git branch -M main

# 6. Link to your GitHub remote repository
git remote add origin https://github.com/vishnuu-dharan/VoiceAI.git

# 7. Push the code to GitHub
git push -u origin main
```
