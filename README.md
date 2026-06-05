# Synapse: Learning, Reinvented by AI

Synapse is an **Adaptive Pedagogical Engine** designed to solve cognitive overload for students. Rather than relying on static, "one-size-fits-all" learning materials, Synapse digests heterogeneous inputs and transforms them into personalized, interactive micro-learning sessions. The application is built as a highly-modularized full-stack architecture using a **React + Vite + Tailwind** frontend and an **Express.js + Prisma (Neon Postgres)** backend.

## 🚀 Key Features and Inner Workings

### 1. Multimodal Knowledge Ingestion
Students often study across various formats. Our ingestion layer supports:
- **Optical Character Recognition (OCR):** Powered by Azure Cognitive Vision, it extracts and cleans text from complex PDFs and images.
- **High-Speed Voice I/O:** Using Azure Cognitive Speech Services, we offer sub-200ms speech-to-text (STT) and neural voice synthesis (TTS) for hands-free learning.
- **Manual Keyboard Input:** Traditional text insertion for immediate processing.

### 2. Contextual Intelligence Layer & Adaptive Cognitive Scaling
Powered by strictly prompted **Azure OpenAI GPT-4o** models, Synapse mutates the cognitive depth of your study notes on the fly. 
- The system supports 5 distinct cognitive levels (from "ELI5" simplifications up to "PhD Academic" detail).
- The models extract semantic relationships and normalize the data so it can be formatted into bulleted summaries or in-depth explanations dynamically.

### 3. Native Language Support
The AI natively supports processing, generating, and speaking in 10+ Indic and global languages. Crucially, the localization is managed without multi-step English hop-dependencies. If a user provides notes in English but prefers learning in Hindi, the system adapts instantly.

### 4. Zero-Shot JSON Quiz Synthesis
Instead of merely summarizing, Synapse actively tests user competency. The backend enforces strict JSON-schema generation through GPT-4o to construct dynamic, multiple-choice quizzes designed to test logical understanding rather than rote memorization. 

### 5. Metacognitive Feedback & Brain Fatigue Detector
- The platform tracks user quiz attempts (scores, hours of the day, day of the week).
- Using **K-Means clustering cross-analyzed by GPT-4o**, Synapse categorizes learning attempts into High, Medium, and Low cognitive performance buckets. 
- It uses this to deduce **Brain Fatigue**, recommending a personalized study schedule that optimizes peak productivity windows.

### 6. Fallback-Resilient Study Planner
Generating study plans shouldn't rely entirely on an API. If the Azure OpenAI generation fails or times out, the backend automatically fails over to a deterministic algorithm based on exam dates and difficulty weighting, ensuring users always receive their schedule.

---

## 🏗️ Project Structure

```
Synapse/
├── .env                # All environment variables (DO NOT COMMIT)
├── .env.example        # Template with placeholder values (safe to commit)
├── package.json        # Root scripts to run everything
├── client/             # React + Vite + Tailwind frontend + Zustand
├── server/             # Express + TypeScript backend + AI Service Routes
├── shared/             # Shared TypeScript types/utilities
└── prisma/             # Database schema & migrations for Neon Postgres
```

## 🛠️ Getting Started

### 1. Environment Setup

```bash
# Copy the example env file
cp .env.example .env

# Edit .env and fill in your real API keys (Database, Azure OpenAI, Azure SDKs, etc.)
```

### 2. Install Dependencies

```bash
# Install root, client, server, and shared dependencies simultaneously
npm install
cd client && npm install && cd ..
cd server && npm install && cd ..
cd shared && npm install && cd ..
```

### 3. Database Setup (Neon Postgres)

```bash
# Generate Prisma client for the server
cd server && npx prisma generate --schema=../prisma/schema.prisma

# Run migrations (if needed on your Neon DB instance)
npx prisma migrate dev --schema=../prisma/schema.prisma
```

### 4. Run the Project Locally

```bash
# From the project root — concurrent start of both client and server development servers
npm run dev

# Or run individually
npm run dev:server
npm run dev:client
```

### 5. Build for Production

```bash
npm run build
npm start
```

## 🌐 Environment Variables

See [`.env.example`](.env.example) for the full list of required variables. Key sections:

| Section | Variables | Used By |
|---------|-----------|---------|
| Database | `DATABASE_URL` | Prisma / Server |
| Server | `PORT`, `JWT_SECRET` | Server |
| AI Services | `AZURE_OPENAI_*`, `GROQ_API_KEY`, `GEMINI_API_KEY` | Server |
| Azure Cognitive | `AZURE_VISION_*`, `AZURE_SPEECH_*`, `AZURE_TRANSLATOR_*` | Server |
| Azure Storage | `AZURE_STORAGE_CONNECTION_STRING`, `AZURE_STORAGE_CONTAINER` | Server |
| Client | `VITE_API_URL` | Client (Vite) |

---
**Synapse – Where AI doesn't just answer, it understands how you learn.**
