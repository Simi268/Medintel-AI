# 🩺 MedIntel AI
### An AI-Powered Healthcare Intelligence Platform

MedIntel AI is an AI-powered healthcare assistant designed to make medical information more accessible and understandable. It combines conversational AI, medical document processing, OCR, and intelligent healthcare utilities into a unified platform.

Users can interact with an AI healthcare assistant, analyze medical reports, explore medication information, check potential drug interactions, and receive AI-generated insights through an intuitive conversational interface.

<p align="center">
  <a href="https://medintel-ai-f9gv.vercel.app/">
    <img src="https://img.shields.io/badge/Live_Demo-14b8a6?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
  <a href="https://medintel-ai-75k0.onrender.com/docs">
    <img src="https://img.shields.io/badge/API_Documentation-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  </a>
</p>

---

## 🖥️ Application Preview

<p align="center">
  <img src="./assets/medintel-dashboard.png" alt="MedIntel AI Dashboard" width="100%" />
</p>

---

## Core Capabilities

### 1. AI Healthcare Assistant
- Conversational symptom analysis and general medical guidance.
- Context-aware follow-up conversations.
- Natural language interaction powered by LLMs.
- Patient-friendly healthcare explanations.

### 2. Medical Report Intelligence
- PDF and medical image uploads.
- OCR-based text extraction.
- Medical document processing.
- AI-generated report explanations.
- Simplified summaries of complex medical information.

### 3. Medication Intelligence
- Medication information lookup.
- Side-effect explanations.
- Safety precautions.
- Potential drug interaction guidance.

### 4. Medical Image Analysis
- Medical image uploads.
- AI-powered visual observations.
- General healthcare insights.
- Safety recommendations.

### 5. Smart Conversation Management
- Persistent conversation history.
- Automatically generated conversation titles.
- Context-aware follow-up questions.
- User-specific conversation management.

### 6. Voice Interaction
- Speech-to-text input.
- Text-to-speech responses.
- Hands-free interaction.

### 7. Additional Healthcare Utilities
- BMI calculation.
- Health category classification.
- Quick wellness assessment.

### 8. Authentication & Security
- User registration and login.
- JWT-based authentication.
- Protected API routes.
- Persistent user sessions.

---

## 🏗️ System Architecture

MedIntel AI follows a client-server architecture, with a React-based frontend communicating with a FastAPI backend.

```text
                 USER
                   |
                   ▼
          REACT + TYPESCRIPT
             FRONTEND
                   |
                   ▼
             FASTAPI
             BACKEND
                   |
          ┌────────┼─────────┐
          |        |         |
          ▼        ▼         ▼
       AUTH     LANGCHAIN   OCR / IMAGE
       LAYER      LAYER     PROCESSING
          |        |         |
          |        ▼         |
          |    GROQ API      |
          |        |         |
          |    LLAMA MODELS  |
          |        |         |
          └────────┼─────────┘
                   |
                   ▼
            POSTGRESQL
             DATABASE
                   |
                   ▼
          AI-GENERATED INSIGHTS
                   |
                   ▼
             USER INTERFACE
```

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| UI Components | Lucide React |
| API Communication | Axios |
| Backend | Python, FastAPI |
| ORM | SQLAlchemy |
| Database | PostgreSQL |
| Authentication | JWT |
| LLM Integration | Groq API |
| Language Models | Llama 3.3 70B Versatile, Llama 4 Scout 17B Instruct |
| AI Framework | LangChain |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| OCR | Tesseract OCR |
| Image Processing | OpenCV |
| PDF Processing | PyMuPDF, PDF2Image |
| Deployment | Vercel, Render |

---

## 🧠 AI & Document Processing Workflow

The platform combines language models and document-processing technologies to convert user inputs and medical documents into understandable information.

**Medical Report Processing**

```text
Medical Report Upload
        |
        ▼
PDF / Image Processing
        |
        ▼
OCR Text Extraction
        |
        ▼
Extracted Medical Information
        |
        ▼
LangChain Processing
        |
        ▼
Groq API + Llama Models
        |
        ▼
AI-Generated Report Explanation
        |
        ▼
Patient-Friendly Summary
```

**Conversational AI Workflow**

```text
User Query
    |
    ▼
React Frontend
    |
    ▼
FastAPI Backend
    |
    ▼
LangChain Integration
    |
    ▼
Groq API
    |
    ▼
Llama Language Models
    |
    ▼
Context-Aware Response
    |
    ▼
Frontend Conversation Interface
```

---

## 📂 Supported File Formats

| Feature | Supported Formats |
|---|---|
| Medical Report Analyzer | PDF, PNG, JPG, JPEG, TXT |
| Medical Image Analysis | PNG, JPG, JPEG |

---

## 🚀 Getting Started

Follow these instructions to run MedIntel AI locally.

### Prerequisites

- Python 3.10+
- Node.js and npm
- PostgreSQL
- Groq API Key
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Simi268/MedIntel-AI.git

cd MedIntel-AI
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment:

```bash
python -m venv venv

venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory:

```env
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=your_postgresql_database_url
```

Replace the placeholder values with your actual credentials.

### 4. Start the Backend Server

```bash
uvicorn app.main:app --reload
```

Backend:

```text
http://localhost:8000
```

API Documentation:

```text
http://localhost:8000/docs
```

### 5. Frontend Setup

Open another terminal:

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

Frontend:

```text
http://localhost:5173
```

---

## ☁️ Deployment

MedIntel AI is deployed using the following services:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | PostgreSQL |

### Live Application

**Frontend:**  
https://medintel-ai-f9gv.vercel.app

**Backend API:**  
https://medintel-ai-75k0.onrender.com

**Interactive API Documentation:**  
https://medintel-ai-75k0.onrender.com/docs

---

## 🔒 Medical Disclaimer

MedIntel AI is an educational and informational healthcare application.

- It does not provide professional medical diagnoses.
- AI-generated information should not replace consultation with qualified healthcare professionals.
- Medication and drug interaction information should always be verified with a qualified healthcare professional.
- The application should not be used for medical emergencies.

---

## 🔮 Future Enhancements

- Multi-language healthcare assistance.
- Healthcare appointment booking integration.
- Healthcare provider recommendations.
- Advanced medical report history.
- Personalized user health dashboard.
- Health risk prediction models.
- Real-time voice conversations.

---

## 👩‍💻 Author

**Simi Kumari**

B.Tech – Computer Science and Engineering

Interested in building AI-powered applications, intelligent systems, and practical solutions using Machine Learning and Generative AI.

---

<p align="center">
  <b>MedIntel AI — Making Healthcare Information More Accessible Through AI.</b>
</p>