# SalesPilot AI - Autonomous Sales Agent SaaS Platform

SalesPilot AI is a production-ready, fully customizable, multi-agent B2B sales automation platform. It drives outbound pipeline creation, qualifies leads, drafts personalized messages, monitors responses, simulates meetings scheduling, and integrates subscriptions for billing monetization.

---

## Technical Stack

- **Frontend**: React (18), TypeScript, TailwindCSS, Lucide Icons, Recharts, Vite.
- **Backend**: Python (3.11), FastAPI, SQLAlchemy, PostgreSQL, Redis cache layer.
- **AI Processing**: Google Gemini Pro (via `google-genai`), falling back to structural heuristics when keys are omitted.
- **Payments**: Stripe Billing Subscriptions (Starter, Professional, Enterprise checkout sessions).
- **Deployment**: Docker, Docker Compose, and Kubernetes Deployment manifests.

---

## Directory Structure

```
salespilot-ai/
├── backend/
│   ├── app/
│   │   ├── api/             # API Routers (auth, leads, campaigns, crm, stripe, analytics, admin)
│   │   ├── core/            # Config settings, database connection, JWT tokens, orchestrator
│   │   ├── models/          # Database models (User, Lead, Campaign, OutreachMessage, Subscription)
│   │   ├── schemas/         # Pydantic validation models
│   │   ├── agents/          # Multi-agent engines (Discovery, Qualification, Outreach, Follow-up, etc.)
│   │   ├── services/        # Stripe payment services and OAuth validation
│   │   └── main.py          # FastAPI application bootstrapper
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/      # Shared components
│   │   ├── pages/           # Dashboard screens, Campaign editors, CRM boards, Billing forms
│   │   ├── services/        # API network client helper
│   │   ├── App.tsx          # Main SPA layout router and navigator
│   │   ├── index.css        # Global themes and CSS grid tokens
│   │   └── main.tsx         # React app bootstrapper
│   ├── index.html
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── Dockerfile
├── k8s/                     # Kubernetes manifests
│   └── deployment.yaml
├── docker-compose.yml
└── README.md
```

---

## Key Features & Multi-Agent Architecture

1. **Lead Discovery Agent**: Searches business directories matching target parameters and fetches contact profiles.
2. **Qualification Agent**: Scrapes firmographic contexts and scores buying intent from 0 to 100.
3. **Outreach Agent**: Generates tailored emails mapping custom placeholders. Keeps a human-in-the-loop validation barrier before sending messages.
4. **Follow-Up Agent**: Monitors replies, evaluates sentiment (positive, neutral, negative), drafts responses, and raises high-value escalations to sales executives.
5. **Revenue Agent**: Suggests pricing updates, aggregates customer lifetime values (LTV), and evaluates account churn risks.
6. **Analytics Agent**: Correlates pipeline metrics and synthesizes bullet-point summaries.

---

## How to Get Started (Local Setup)

### Prerequisites

- Python 3.11+
- Node.js 18+
- Docker & Docker Compose (optional)

### Method 1: Running with Docker Compose

1. Clone or set up the directory as active workspace.
2. Run the services using Docker Compose:
   ```bash
   docker-compose up --build
   ```
3. Open `http://localhost:3000` in your web browser. The API doc is available at `http://localhost:8000/docs`.

### Method 2: Running Manually (Development)

#### Setup Backend API Server:
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a Python virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the development server (automatically creates SQLite database fallback `salespilot.db` if PostgreSQL is not running):
   ```bash
   python app/main.py
   ```

#### Setup Frontend Dashboard:
1. Navigate to the frontend directory in a separate terminal:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
4. Open the displayed URL (typically `http://localhost:5173`) in your browser.

---

## Developer Demo Credentials

On startup, the database auto-bootstraps a default system administrator user. You can log in using:
- **Email**: `admin@salespilot.ai`
- **Password**: `adminpassword`

Alternatively, type any email and click **"Continue with Google OAuth"** to test the secure Google login signup workflow!

---

## Sandbox / Dry-Run Testing

1. Log in or sign up with a new user.
2. In **Lead Discovery**, search for any category (e.g. `SaaS Software`, `Los Angeles, CA`). The Discovery Agent will crawl and find three qualified leads complete with intent and fit scores.
3. In **CRM Pipeline**, you will see the leads arranged inside the Kanban pipeline columns.
4. In **Outreach Engines**, click **Generate Outreach Drafts**. The AI agent compiles cold templates for each lead. You can click **Approve & Send** to simulate sending them.
5. Below the campaigns draft panel, use the **Simulate Prospect Reply** sandbox form to inject incoming replies (e.g., positive intent, unsubscribes) to see the Follow-Up agent auto-draft follow-up templates or move leads into the **Meeting Scheduled** CRM column!
6. Click **Subscriptions** to activate billing. In development, this automatically routes through Stripe sandboxed success loops, upgrading your workspace permissions instantly.
