<div align="center">

# 🏥 MEDIX
### **The Next-Generation AI-Driven Hospital Operational Intelligence Platform.**

*Orchestrating Healthcare Excellence through Predictive AI, Clinical Rules, and Immersive 3D Digital Twins.*

<br>

![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-black?style=for-the-badge&logo=three.js&logoColor=white)
![MongoDB Atlas](https://img.shields.io/badge/MongoDB_Atlas-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini_1.5-8E75B2?style=for-the-badge&logo=google&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

[![Live Demo](https://img.shields.io/badge/🔴_Live_Deployment-Available_Now-green?style=for-the-badge)](https://medix-15sd.vercel.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

---

</div>

Right now, hospitals are operating blindly. **MEDIX** is the antidote. It is an enterprise-grade command center that eradicates operational silos and transforms raw medical data into **hyper-actionable, predictive intelligence**. By fusing advanced AI rule engines (CDSS) with an interactive 3D replica of the hospital environment, MEDIX empowers executives, clinicians, and nurses to make split-second, life-saving decisions with absolute confidence. 

---

## 🛑 1. The Problem Statement

**The Healthcare System is Bleeding Efficiency.**
Every day, hospital bottlenecks, siloed data, and reactive decision-making cost lives and millions of dollars. Medical staff are constantly battling burnout, critical equipment is misplaced during emergencies, and patient safety is compromised by avoidable drug interactions or delayed SLA responses. **Current Hospital Information Systems (HIS) are merely glorified ledgers.** They record history; they do not predict the future.

## 🔭 2. The Solution Vision

**From Reactive Ledgers to Proactive Intelligence.**
MEDIX introduces an **Autonomous Intelligence Layer** to hospital management. 
Our vision is simple: zero operational friction. 
* **For Clinicians**: A robust Clinical Decision Support System (CDSS) analyzing vitals, cross-referencing allergies, and predicting patient risk scores in milliseconds.
* **For Executives**: A 3D Digital Twin that brings the hospital floor to the boardroom, allowing instant visibility into capacity, workload, and resource bottlenecks before they escalate.

---

## ⚡ 3. Core Features & Engineering Depth

| Feature | Technical Value & Impact |
| :--- | :--- |
| **🧠 Clinical Decision Support System (CDSS)** | **Impact:** Prevents fatal errors. **Depth:** A deterministic Python rules engine evaluating complex vitals, parsing multi-drug interaction matrices, and scaling laboratory flag anomalies in real time without Hallucinations. |
| **🌐 Immersive 3D Digital Twin** | **Impact:** Unprecedented spatial awareness. **Depth:** Powered by `React Three Fiber`, mapping physical ward coordinates to dynamic state data. Visualizes real-time bed capacity and staff movement directly in the browser with 60 FPS performance. |
| **🤖 AI Suggestion Pipeline (LangGraph)** | **Impact:** Radically reduces communication SLAs. **Depth:** A 3-stage LLM pipeline (Intent Classification ➔ Knowledge Retrieval ➔ Draft Generation) using Gemini 1.5 Pro to auto-draft patient query responses based on precise intent and urgency protocols. |
| **📊 Predictive Workload Analytics** | **Impact:** Eliminates staff burnout and overtime costs. **Depth:** Time-series aggregations on MongoDB, profiling historical patient flow to dynamically re-allocate underutilized nursing staff across departments. |
| **⚡ Real-time SLA Tracking** | **Impact:** Ensures zero patient neglect. **Depth:** Watchdog workflows dynamically tracking admission-to-treatment windows, firing escalation webhooks if time-to-treatment policies are breached. |

---

## 🏗️ 4. System Architecture

Seamless, scalable, and horizontally distributed. MEDIX decouples heavy backend inference pipelines from lightweight interactive frontends.

```text
┌─────────────────────────────────────────────────────────┐
│                 React Frontend (Vite)                   │
│  ┌──────────────┐ ┌──────────────┐ ┌─────────────────┐  │
│  │ 3D Digital   │ │ Interactive  │ │ Clinical        │  │
│  │ Twin (R3F)   │ │ Dashboards   │ │ Portals         │  │
│  └──────────────┘ └──────────────┘ └─────────────────┘  │
│  ┌───────────────────────────────────────────────────┐  │
│  │   Axios HTTP Client / Real-Time Data Fetching     │  │
│  └───────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTP REST 
┌──────────────────────────▼──────────────────────────────┐
│                FastAPI Backend (Python)                 │
│  ┌──────────────┐ ┌──────────────┐ ┌─────────────────┐  │
│  │   REST API   │ │   CDSS Rule  │ │  Workflow AI    │  │
│  │  Endpoints   │ │   Engine     │ │  Router         │  │
│  └──────────────┘ └──────────────┘ └─────────────────┘  │
│  ┌──────────────┐ ┌──────────────┐ ┌─────────────────┐  │
│  │ Predictive   │ │ Simulation & │ │ JWT Auth        │  │
│  │ Analytics    │ │ Optimization │ │ Middleware      │  │
│  └──────────────┘ └──────────────┘ └─────────────────┘  │
└──────────────────────────┬───────────────┬──────────────┘
                           │               │
┌──────────────────────────▼────┐ ┌────────▼──────────────┐
│        MongoDB Atlas          │ │ Google Gemini 1.5 Pro │
│  patients │ workloads │ sla   │ │   LangGraph Agentic   │
│  staff │ wards │ metrics      │ │   Suggestion Pipeline │
└───────────────────────────────┘ └───────────────────────┘
```

---

## 📁 4.1 Project Structure

```text
medix-all_in_one_hospital-platform/
├── backend/
│   ├── main.py                     # FastAPI main server + all routers
│   ├── mongo.py                    # MongoDB Atlas Connection
│   ├── cdss_engine.py              # Clinical Decision Support Rules
│   ├── routers/                    # Modular API Endpoints
│   │   ├── dashboard.py            # Hospital metrics & KPI feeds
│   │   ├── patient_api.py          # Patient data & records
│   │   ├── predictive.py           # Workload & burnout models
│   │   ├── alerts.py               # SLA warnings
│   │   ├── workflow_ai_router.py   # AI pipeline router
│   │   └── ...
│   ├── seed_data.py                # Database seed generator
│   └── requirements.txt            
├── ai-response-suggestions/
│   ├── pipeline.py                 # LangGraph Pipeline Orchestrator
│   ├── intent_classifier.py        # Gemini-driven intent routing
│   ├── knowledge_retriever.py      # Vector DB retriever
│   └── draft_generator.py          # Response drafter
├── frontend/
│   ├── index.html                  
│   ├── package.json                # Vite + React 19 dependencies
│   ├── src/
│   │   ├── App.jsx                 # Routing + React context
│   │   ├── components/             
│   │   │   ├── three/              # 3D Digital Twin Assets
│   │   │   ├── KPICard.jsx         # Executive metrics cards
│   │   │   ├── ChartCard.jsx       # Recharts data viz
│   │   │   └── FloatingAssistant.jsx
│   │   ├── pages/                  # Route Views (Dashboard, Portals)
│   │   └── services/               # Axios API clients
└── README.md
```

---

## 🔌 4.2 Core API Endpoints

### **Dashboards & Operations**
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/dashboard/kpis` | Real-time hospital metrics & KPI data |
| `GET` | `/api/workload/overview` | Doctor/Nurse burnout and workload analysis |
| `GET` | `/api/sla/status` | Active SLA breaches and warnings |
| `GET` | `/api/alerts/recent` | Recent critical alerts stream |

### **3D Digital Twin & Wards**
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/digital_twin/state` | Coordinates and states for the 3D replica |
| `GET` | `/api/ward/list` | Live bed capacity and status per ward |

### **Clinical Decision Support (CDSS)**
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/cdss/evaluate` | Analyze vitals, labs, and drug cross-reactivity |
| `GET` | `/api/patient/{id}/risk` | Predict clinical risk score over time |

### **Agentic AI Pipeline**
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/workflow/ai_suggest` | LangGraph Intent & Draft generation |
| `GET` | `/api/assistant/query` | Gemini-powered NLP data retrieval |
| `POST` | `/api/simulation/run` | Monte Carlo hospital stress-test |

---

## 🛠️ 5. The Tech Stack

Chosen strictly for **speed, scale, and enterprise reliability**.

### **Frontend (The Experience Layer)**
* **Vite + React 19:** Instant Hot Module Replacement (HMR) and optimized build times.
* **React Three Fiber & Drei:** Declarative 3D context enabling complex spatial simulations.
* **Tailwind CSS v4 + Framer Motion:** Micro-animations and zero-runtime CSS footprint for a premium, accessible visual hierarchy.

### **Backend (The Neurological Core)**
* **Python + FastAPI:** Fully asynchronous web framework handling extreme throughput and AI pipeline integrations natively.
* **Pydantic:** Bulletproof schema validation and type-safety.
* **MongoDB Atlas + Motor:** Asynchronous NoSQL capabilities, scaling effortlessly with unpredictable clinical data shapes.
* **LangGraph + LangChain:** Modular state-machine orchestration for complex, multi-agent reasoning tasks.

---

## 🎨 6. UI/UX Analysis

The MEDIX interface is a masterclass in **Cognitive Load Reduction**:
* **Visual Hierarchy:** Dark-mode by default, utilizing lime and cyber-blue accents to draw clinical attention exclusively to high-risk anomalies.
* **Progressive Disclosure:** Complex telemetry is tucked behind intuitive collapsible sidebars, presenting only macro-KPIs on the root dashboard.
* **Interaction Flow:** Seamlessly pivots from a top-down statistical chart (Recharts) to a localized spatial view (3D Digital Twin) in a single click, marrying data with physical reality.

---

## 🚀 7. Innovation & Differentiation

Why will this win hackathons and secure seed funding?
**Most healthcare tools are data vacuums. MEDIX is a data synthesizer.**
While competitors provide generic dashboards, MEDIX fuses **Agentic AI** with **Spatial Mapping**. The integration of `LangGraph` for patient communication and a deterministic `CDSS` engine for clinical safety creates an unprecedented hybrid of deterministic reliability and non-deterministic conversational intelligence. It's not a web app; it's a **hospital operating system**.

---

## 🧠 8. AI/ML Intelligence Layer

MEDIX doesn’t just use "AI" as a buzzword; it builds a structured orchestration pipeline.
1. **Intent Classification:** Uses Gemini to intercept a patient message, classifying its clinical urgency (Low vs. Critical).
2. **Context Retrieval:** Queries the decentralized knowledge base for standard operating procedures (SOPs).
3. **Draft Generation:** Fuses the SOPs with the patient's tone to instantly draft a clinically-safe response for the doctor's approval.
4. **Autonomous Simulation:** Runs Monte Carlo-style stress-tests to predict ICU overflow during pandemic surges.

---

## ⚙️ 9. Installation & Setup

Execute the ultimate deployment sequence.

### **Prerequisites**
- Node.js (v18+)
- Python (v3.10+)
- MongoDB Atlas Cluster URI
- Google Gemini API Key

### **1. Bootstrapping the Backend**
```bash
git clone https://github.com/MR-WHOAMEYE/medix-all_in_one_hospital-platform.git
cd medix-all_in_one_hospital-platform/backend

# Create insulated virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install critical dependencies
pip install -r requirements.txt

# Configure Environment Variables
echo "MONGO_URI=your_mongodb_cluster_uri" > .env
echo "GEMINI_API_KEY=your_gemini_api_key" >> .env
echo "ALLOWED_ORIGINS=http://localhost:5173" >> .env

# Ignite FastAPI
python main.py
```

### **2. Bootstrapping the Frontend**
```bash
cd ../frontend

# Resolve dependencies
npm install

# Launch Development Server
npm run dev
```
> Access the mission control at: `http://localhost:5173`

---

## 📈 10. Scalability & Future Scope

This architecture is engineered to evolve into a multi-tenant SaaS unicorn:
* **IoT Edge Integration:** Direct ingestion of patient monitor telemetry via MQTT web-sockets for sub-millisecond alerting.
* **Federated Learning:** Hospitals training localized ML anomaly models without exposing PII/HIPAA data to a central cloud.
* **Supply Chain Interoperability:** Integrating the 3D Digital Twin directly with ERP systems (like SAP) to track pharmaceutical inventory visually.

---

## 🎬 11. Demo & Visuals

Here is where the magic happens:

<div align="center">
  <!-- Place your stunning deployment screenshot or GIF here -->
  <img src="./frontend/public/MEDIX-Photoroom.png" alt="MEDIX Dashboard" width="600px" style="border-radius: 8px; box-shadow: 0 4px 15px rgba(0,0,0,0.5);">
  <br><br>
  <b><a href="https://medix-15sd.vercel.app/">🔥 Experience the Live Platform 🔥</a></b>
</div>

---

## 🌍 12. Societal Impact

MEDIX tackles the **Quadruple Aim** of modern healthcare:
1. Enhancing patient experience.
2. Improving population health.
3. Reducing costs (through operational efficiency).
4. **Improving the work life of health care providers** (by slashing cognitive overload and administrative burden).

---

## 🤝 13. Contribution

We run a professional open-source collective. If you possess elite engineering skills in React Three Fiber, Fast-API architecture, or LLM Orchestration, we want you.
Make sure to read our `CONTRIBUTING.md` (coming soon) and enforce strict typing and documentation on all PRs.

---
## 👥 Meet the Team
<td align="center">
      <a href="https://github.com/Vanjinathan23">
        <img src="https://avatars.githubusercontent.com/u/205274397?v=4" width="100px;" alt="Vanjinathan S"/>
        <br /><sub><b>Vanjinathan S</b></sub>
      </a>
      <br />The Developer
    </td>

## 📜 14. License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">
  <h3><b>MEDIX</b> | <i>Tomorrow’s Healthcare, Solved Today.</i></h3>
  <p>Built unapologetically for peak performance. Dare to innovate.</p>
</div>
