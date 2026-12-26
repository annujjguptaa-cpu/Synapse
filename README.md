# 🧠 Synapse OS: Watch Your AI Agents Work as a Team

> **Synapse: see what your agents are doing before they surprise you.** A live dashboard that shows a swarm of AI agents as a map, tracks what each one costs, scores how likely its answers are to be made up, and lets a human approve, pause or stop it.

[![Node](https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://github.com/annujjguptaa-cpu/Synapse)
[![Status](https://img.shields.io/badge/Status-Live%20Demo-34d399?style=for-the-badge)](https://synapse-one-theta.vercel.app)
[![Stack](https://img.shields.io/badge/Stack-React%20%7C%20Socket.IO%20%7C%20Supabase%20%7C%20Gemini-3455fa?style=for-the-badge)](https://github.com/annujjguptaa-cpu/Synapse)
[![Works Offline](https://img.shields.io/badge/Demo%20Swarm-No%20Keys%20Needed-e8590c?style=for-the-badge)](https://github.com/annujjguptaa-cpu/Synapse)

---

## 🔗 Try It & Find It

* **Live app:** [https://synapse-one-theta.vercel.app](https://synapse-one-theta.vercel.app)
* **Source code:** [https://github.com/annujjguptaa-cpu/Synapse](https://github.com/annujjguptaa-cpu/Synapse)
* **Backend health check:** [https://synapse-z55b.onrender.com/api/v1/health](https://synapse-z55b.onrender.com/api/v1/health) (the free host sleeps when idle, so the first request can take up to a minute)
* **Run it yourself:** the **Demo Swarm** needs no API keys at all (see [Getting Started](#-getting-started)).

---

## 💡 Why Synapse?

Synapse is a passion project that grew out of one small question: **when AI agents start working together, how do you know what they are actually doing?**

One chatbot is easy to understand: you ask, it answers. But the moment several agents start handing work to each other, deciding things and spending money, it becomes a black box. I wanted to open that box and watch it, like a control room for a small team of digital workers.

### The Problem
Agent frameworks are getting better every month, but they all share the same blind spots:

* You cannot easily **see** which agent is doing what, or who handed work to whom.
* Costs and token usage pile up quietly.
* Agents sometimes state things confidently that are not true.
* When something looks wrong, there is rarely a button to **stop it**.

### What Synapse Does
**Synapse** is a web app that sits on top of any agent system and shows it live. It does not build agents. It watches them.

1. A **swarm map** draws every agent as a node, and lights up the line between two agents when work is handed over.
2. A **cost tracker** keeps tokens, spend and latency for each agent.
3. A **hallucination risk score** (HRS) rates each output and can pause an agent that looks unreliable.
4. **Human controls** let you approve risky actions, pause an agent, or stop the whole swarm.
5. A **connect API and Python SDK** let your own agents stream events in from anywhere.
6. An **AI builder** chat turns plain English into automation workflows.

**One dashboard, any agents:** the built-in demo agents and your own external agents use the same map, the same scoring and the same controls.

---

## ⚙️ How Synapse Functions

### 1. Simplified System Flowchart
```mermaid
flowchart TD
    A["🤖 Agents<br/>(demo or your own)"] -->|"1. Send events"| B["🧠 Synapse Server"]
    B -->|"2. Score every output"| C{"🛡️ Hallucination Engine<br/>3 tiers"}
    C -->|"3. Live updates"| D["🗺️ Dashboard<br/>map, logs, costs"]
    D -->|"4. Human decides"| E["🙋 Approve / Pause / Kill"]
    E -->|"5. Control state"| B
    B -->|"6. Agents read it"| A
```

### 2. Full System Execution Flowchart
```mermaid
flowchart TD
    subgraph Sources ["Where events come from"]
        S1["Demo simulator<br/>3 scripted scenarios"]
        S2["AI orchestrator<br/>5 Gemini-powered agents"]
        S3["External agents<br/>Python SDK or plain HTTP"]
    end

    subgraph Ingestion ["Ingestion"]
        S3 --> I1["POST /api/v1/events<br/>x-synapse-key header"]
        I1 --> I2["Check key, validate fields,<br/>register agent on first sight"]
    end

    subgraph Scoring ["Scoring"]
        S1 & S2 & I2 --> H1["Tier 1: telemetry maths"]
        H1 --> H2["Tier 2: behavioural contracts"]
        H2 --> H3["Tier 3: sandboxed verifier"]
        H3 --> H4{"HRS vs thresholds<br/>0.45 / 0.70 / 0.85"}
        H4 -->|"0.85 or more"| H5["Auto-pause agent"]
    end

    subgraph Delivery ["Delivery"]
        H4 --> D1["Socket.IO events<br/>agent:update, activity, handoff, approval"]
        H5 --> D1
        D1 --> D2["SynapseContext.jsx"]
    end

    subgraph UI ["What you see"]
        D2 --> U1["Swarm map (React Flow)"]
        D2 --> U2["Decision timeline"]
        D2 --> U3["Agent detail panel"]
        D2 --> U4["Command Center"]
    end

    U3 -->|"Kill, pause, resume, approve"| C1["Control state"]
    C1 -->|"Returned with each event<br/>or read from /control"| S3
```

---

## 🏗️ System Architecture

### 1. Simplified Architecture Diagram
```mermaid
flowchart LR
    FE["🎨 Frontend<br/>React + Vite"] <-->|"REST / Socket.IO"| BE["⚙️ Observatory Server<br/>Node.js + Express"]
    BE <-->|"Prompts"| AI["🤖 Google Gemini"]
    BE <-->|"Events and data"| DB["🗄️ Supabase<br/>PostgreSQL"]
    FE <-->|"Sign in"| AU["🔐 Firebase Auth"]
    BE <-->|"Workflows"| PY["🐍 FastAPI engine<br/>+ n8n"]
```

### 2. Full Detailed Architecture Diagram
```mermaid
flowchart TD
    subgraph Frontend_Layer ["Frontend Layer (src/)"]
        F1["Landing and info pages"]
        F2["Login and Register (Firebase)"]
        F3["Observatory: Demo Swarm / Live External,<br/>Graph Flow / Swarm Metrics"]
        F4["Command Center"]
        F5["AI Builder (Neural Core)"]
        F6["Orchestration Editor (n8n iframe)"]
        F7["Settings"]
        F8["SynapseContext: global state"]
    end

    subgraph Backend_Layer ["Observatory Server (backend/synapse-observatory/server)"]
        B1["index.js: REST, Socket.IO, CORS"]
        B2["agentSimulator.js"]
        B3["AIAgentOrchestrator.js"]
        B4["HallucinationDetector.js"]
        B5["External agent registry and API v1"]
        B6["supabase.js: optional persistence"]
    end

    subgraph Engines ["Other services"]
        E1["synapse-backend/engine.py<br/>FastAPI DAG executor"]
        E2["n8n (Docker)"]
        E3["sdk/python/synapse_sdk.py"]
    end

    subgraph Cloud ["Cloud"]
        C1["Gemini API"]
        C2["Supabase Postgres"]
        C3["Firebase Auth"]
    end

    F8 <--> B1
    F2 --> C3
    F5 --> C1
    F6 --> E2
    B1 --> B2 & B3 & B5
    B2 & B3 & B5 --> B4
    B3 --> C1
    B1 --> B6 --> C2
    E3 -->|"HTTP"| B5
    E1 --> C1
```

---

## 📑 Step-by-Step Functioning

### A. Watching the Demo Swarm
1. **Open the Observatory** and stay on **Demo Swarm**. Five agents appear: Inventory, Procurement, Finance, Logistics and Pricing.
2. **Pick a scenario** from the top bar (Invoice OCR Processing, WhatsApp Custom Order or Self-Healing Supply Chain).
3. **Events flow:** the simulator emits `activity`, `agent-status`, `agent-handoff` and `approval-added`, with small delays that mimic real model thinking time.
4. **The map reacts:** a node glows while its agent is `PROCESSING`, and the edge between two agents lights up on every handoff.
5. **Read the story:** the timeline shows each step in order, and clicking an agent opens its logs, cost and risk score.

### B. Connecting a Real Agent
1. **Get a key:** pick any secret string and put it in `SYNAPSE_API_KEYS` on the server (either `key` or `projectId:key`).
2. **Send an event** with the key in the `x-synapse-key` header and your `projectId` in the body.
3. **Synapse checks and scores it:** the key is verified, the fields are validated, a new agent node is created if the ID is new, and the output is scored.
4. **Switch to Live External** in the Observatory. Your agents show up with their own calls, tokens, cost and risk.
5. **Hand off work:** set `handoffTo` on an event and the edge between your two agents lights up just like in the demo.

### C. Staying in Control
1. **Approvals:** an agent that is about to do something expensive or sensitive posts an approval request. A card appears on the dashboard, and the agent waits.
2. **Decide:** Approve or Reject. The agent reads the answer and continues or backs off.
3. **Pause, resume, kill:** every agent has buttons for these. The new state is returned with the agent's next event, or can be read from the control endpoint.
4. **Auto-pause:** if an output's risk score reaches 0.85, Synapse pauses that agent on its own.

### D. The AI Builder
1. **Describe a workflow** in plain English in the Neural Core chat.
2. **Gemini answers** with an explanation and n8n-compatible workflow JSON.
3. **Paste it** into the Orchestration Editor (an embedded n8n) with Ctrl+V.

### E. Demo Swarm vs Live External
| | Demo Swarm | Live External |
|---|---|---|
| Source | Built-in simulator and optional Gemini scenarios | Your own agents over HTTP |
| Setup | None | A key in `SYNAPSE_API_KEYS` |
| Agents | Inventory, Procurement, Finance, Logistics, Pricing | Whatever IDs you send |
| Good for | Seeing how Synapse looks and feels | Watching real systems |
| If the server is down | Falls back to a local simulator in the browser | Nothing arrives until it is back |

---

## ✨ Features & UI

* **Live swarm map:** agents as nodes on a React Flow canvas, with animated handoff edges and glowing active nodes.
* **Two views:** Graph Flow for the topology and Swarm Metrics for the numbers.
* **Cost, token and latency tracking** for every agent.
* **Activity and decision log** in a terminal style, in order.
* **Hallucination Risk Score** with warning, high and critical colours, and auto-pause.
* **Human approvals** shown as cards with Approve and Reject buttons.
* **Kill, pause, resume and restart** per agent, plus a kill-all for the whole swarm.
* **Scenario timelines** that show how a multi-step scenario was resolved.
* **External agent API and Python SDK** with a context manager that times each step for you.
* **Command Center** with system stats, agent status and business data.
* **AI Builder (Neural Core):** a Gemini chat with a 3D sphere that writes n8n workflows.
* **Orchestration Editor:** an embedded, re-skinned n8n.
* **Workflow engine:** a FastAPI service that runs node-and-edge workflows in the right order.
* **Landing site** with pricing, about, careers, case studies, contact and legal pages.

---

## 🎬 The Three Demo Scenarios

| Scenario | Flow | What it shows |
|---|---|---|
| **Invoice OCR Processing** | Inventory → Procurement → Finance | Routine data entry that only raises a flag when stock is low or a budget needs sign-off |
| **WhatsApp Custom Order** | Pricing → Inventory → Logistics | A messy customer message turned into a priced, scheduled order |
| **Self-Healing Supply Chain** | Weather alert → Logistics → Pricing → Inventory → Procurement | A cyclone on a shipping route triggers recalculated delays, adjusted prices, reserved safety stock and a backup supplier |

---

## 📈 Sample Run

**Scenario:** a single test event sent to the deployed backend from PowerShell.

```powershell
Invoke-WebRequest -Uri "https://synapse-z55b.onrender.com/api/v1/events" `
  -Method POST `
  -Headers @{ "Content-Type" = "application/json"; "x-synapse-key" = "<your-key>" } `
  -Body '{"projectId":"my-app","agentId":"agent-1","agentName":"Test","status":"PROCESSING","task":"Hello Synapse"}'
```

| Result | Meaning |
|---|---|
| `ok: true` | The key was accepted and the event was stored |
| `hrs: 0` | The first, plain output scored zero risk |
| `control: "running"` | An operator has not paused or killed this agent |

In the Observatory, the toggle changes to **Live External (1)** and a node named *Test* appears.

---

## 🛡️ How the Hallucination Risk Score Works

Synapse never needs to read your private data to give a first opinion. It combines up to three layers.

| Tier | What it uses | Always on? |
|---|---|---|
| **1. Mathematical** | Output entropy, latency, cost, confidence, token counts, repeated outputs, compared with that agent's own rolling baseline (last 20 samples) | Yes |
| **2. Behavioural contracts** | Rules you write, such as forbidden words or allowed ranges ("confidence must be 0 to 100") | Opt-in |
| **3. Sandboxed verifier** | A checker that runs on your own infrastructure and sends back only a verdict | Opt-in |

### Combining the tiers

$$\text{HRS} = \begin{cases} T_1 & \text{Tier 1 only} \\ 0.35\,T_1 + 0.65\,T_2 & \text{Tiers 1 and 2} \\ 0.10\,T_1 + 0.20\,T_2 + 0.70\,T_3 & \text{all three tiers} \end{cases}$$

The more a tier knows about *your* definition of correct, the more it is trusted.

### Thresholds
| HRS | Level | What happens |
|---|---|---|
| 0.45 and above | Warning | Amber badge on the agent |
| 0.70 and above | High | Red badge and an alert |
| 0.85 and above | Critical | Agent is **paused automatically** |

### Workflow ordering
The Python engine sorts workflow nodes with **Kahn's algorithm** (a topological sort) and refuses to run a graph that contains a cycle.

---

## 🛠️ Detailed Tech Stack Breakdown

### Languages
| Language | Usage |
|---|---|
| **JavaScript (ES6+)** | Frontend app and the Node.js server |
| **Python 3.10+** | Workflow engine and the agent SDK |
| **HTML5 / CSS3** | Pages, layout and styling |

### Technologies & Libraries
| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | React 19, Vite, React Router 7 | App shell and routing |
| **Frontend** | Tailwind CSS 3, framer-motion | Styling and animation |
| **Frontend** | React Flow (`@xyflow/react`), dagre | Swarm map and auto layout |
| **Frontend** | three.js, `@react-three/fiber`, recharts | 3D sphere and charts |
| **Auth** | Firebase Authentication | Email and password sign-in |
| **Data** | Supabase (PostgreSQL, Row Level Security) | Profiles, products, leases and event storage |
| **Server** | Node.js, Express, Socket.IO | REST API and real-time events |
| **AI** | Google Gemini | AI Builder and real-agent scenarios |
| **Workflows** | FastAPI, n8n (Docker) | DAG execution and visual automation |
| **Hosting** | Vercel and Render | Frontend and backend |
| **Quality** | Node test runner, oxlint | Backend tests and linting |

*Exact dependency versions are in `package.json` and `synapse-backend/requirements.txt`.*

---

## 🔌 API Endpoints

### Agent connection API (v1)
| Method | Route | Purpose |
|---|---|---|
| POST | `/api/v1/events` | Report one agent step (needs `x-synapse-key`) |
| GET | `/api/v1/agents` | List known external agents |
| GET | `/api/v1/agents/:agentId/control?projectId=` | Read `running`, `paused` or `killed` |
| POST | `/api/v1/approvals` | Create an approval card on the dashboard |
| GET | `/api/v1/health` | Service status and version |

**Event body**
```json
{
  "projectId": "my-app",
  "agentId": "researcher-1",
  "agentName": "Web Researcher",
  "role": "Research Agent",
  "status": "PROCESSING",
  "task": "Scraping financial data",
  "output": "Found 15 articles",
  "model": "gpt-4o",
  "tokensIn": 400,
  "tokensOut": 150,
  "costUsd": 0.003,
  "latencyMs": 120,
  "confidence": 0.97,
  "handoffTo": "analyst-1"
}
```
**Response:** `202 { "ok": true, "hrs": 0.04, "control": "running" }`

### Dashboard and control API
| Method | Route | Purpose |
|---|---|---|
| POST | `/api/kill/:agentId`, `/api/kill-all` | Stop one agent or the whole swarm |
| POST | `/api/restart/:agentId`, `/api/restart-all`, `/api/resume/:agentId` | Bring agents back |
| GET | `/api/hallucination/config`, `/api/hallucination/history/:agentId` | Detection settings and score history |
| POST | `/api/hallucination/contracts`, `/verifier/enable`, `/verdict` | Set up Tier 2 and Tier 3 |
| POST | `/api/ai/scenario`, `/api/ai/custom`, `/api/ai/validate-key` | Real Gemini scenarios |
| GET | `/api/health`, `/api/status` | Server state |

### Workflow engine (Python)
| Method | Route | Purpose |
|---|---|---|
| POST | `/api/execute-workflow` | Run a graph of nodes and edges in order |
| GET | `/api/n8n/stats` | Basic n8n statistics |

---

## 🚀 Getting Started

### Prerequisites
* Node.js 18 or higher and Git
* (Optional) Python 3.10+ for the workflow engine and the SDK
* (Optional) Docker for n8n

### Configuration
Synapse reads environment variables. **Firebase and Supabase fall back to a mock mode when their values are missing**, so you can explore the interface before setting up any account.

**Frontend (`.env` in the project root)**

| Variable | Description |
|---|---|
| `VITE_BACKEND_URL` | Where the server runs, for example `http://localhost:4000` |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Your Supabase project URL and public key |
| `VITE_FIREBASE_API_KEY`, `_AUTH_DOMAIN`, `_PROJECT_ID`, `_STORAGE_BUCKET`, `_MESSAGING_SENDER_ID`, `_APP_ID`, `_MEASUREMENT_ID` | Your Firebase web app config |

**Server**

| Variable | Required | Description |
|---|---|---|
| `SYNAPSE_API_KEYS` | For live agents | Comma-separated keys, either `key` or `projectId:key` |
| `ALLOWED_ORIGINS` | Yes | Comma-separated browser origins allowed by CORS (default `http://localhost:5173,http://localhost:3000`) |
| `DASHBOARD_AUTH_TOKEN` | Recommended | Bearer token for operator actions (kill, pause, approvals) |
| `DASHBOARD_AUTH_REQUIRED` | Optional | Set to `true` to enforce the dashboard token |
| `SYNAPSE_VERIFIER_TOKEN` | Optional | Token for the Tier 3 verifier |
| `GEMINI_API_KEY` | Optional | Enables real Gemini scenarios (can also be entered in Settings) |
| `SUPABASE_URL`, `SUPABASE_KEY` | Optional | Store events in Supabase |

Never commit your `.env`. It is already in `.gitignore`.

### 1. Clone and install
```bash
git clone https://github.com/annujjguptaa-cpu/Synapse.git
cd Synapse
npm install
cd backend/synapse-observatory/server && npm install && cd ../../..
```

### 2. Set up the database (optional)
In your Supabase project, open the SQL Editor and run `src/lib/database.sql`.

### 3. Start everything
```bash
npm run dev
```
* **App:** [http://localhost:5173](http://localhost:5173)
* **Server:** [http://localhost:4000](http://localhost:4000) (health at `/api/v1/health`)

### 4. Run the tests
```bash
node --test test/external-agents.test.js
```

### 5. Optional extras
```bash
# Python workflow engine
cd synapse-backend
pip install -r requirements.txt
uvicorn engine:app --reload --port 8000

# n8n editor
docker compose up -d      # http://localhost:5678
```

### 6. Connect your own agents
```bash
# With the server running, stream three fake agents with handoffs
python sdk/python/scripts/fake_agent.py
```

```python
from synapse_sdk import Synapse, AgentKilled

synapse = Synapse(url="http://localhost:4000", api_key="your-key", project_id="my-app")

# One-off event
synapse.report("agent-1", "PROCESSING", task="Analyzing data", tokensIn=400, tokensOut=150)

# Times the step and sends COMPLETED or ERROR for you
with synapse.track("agent-1", "My Agent", "Research") as t:
    t.set_output("Result text")
    t.set_tokens(400, 150)
    t.set_handoff("next-agent")

# Has an operator paused or killed this agent?
state = synapse.check_control("agent-1")   # "running" | "paused" | "killed"

# Ask a human before doing something big
approved = synapse.request_approval("agent-1", "Execute wire transfer", amount=5000)
```

---

## 📁 Repository Structure

```
Synapse/
├── README.md                          # Project documentation
├── package.json                       # Frontend and dev scripts
├── vite.config.js, tailwind.config.js
├── docker-compose.yml                 # n8n
├── vercel.json                        # Hosting rewrites
├── .env.example                       # Placeholders only
├── src/                               # React frontend
│   ├── views/                         # Observatory, CommandCenter, NeuralCorePage, Settings, Login, Landing...
│   ├── components/                    # observatory, liveswarm, chat, layout, common
│   ├── context/                       # AuthContext, SynapseContext
│   ├── engine/AgentSimulator.js       # Browser-side demo simulator
│   ├── hooks/                         # useAuth, useSwarmSocket, useAgentStats
│   └── lib/                           # firebase.js, supabase.js, gemini.js, database.sql
├── backend/
│   ├── server.js                      # Small health and stats API
│   └── synapse-observatory/
│       ├── server/                    # index.js, HallucinationDetector.js, AIAgentOrchestrator.js, agentSimulator.js
│       └── client/                    # Standalone dashboard components
├── synapse-backend/
│   ├── engine.py                      # FastAPI workflow engine
│   └── requirements.txt
├── sdk/python/
│   ├── synapse_sdk.py                 # Python client
│   └── scripts/fake_agent.py          # Fake agents for testing
├── test/
│   └── external-agents.test.js        # Backend tests
├── api/                               # Vercel serverless stubs
└── public/                            # Static assets and 3D brain models
```

---

## 🧪 Try It Out

1. **Health check:** open `/api/v1/health` on your server to confirm it is running.
2. **Demo Swarm:** sign in, open the **Observatory**, stay on **Demo Swarm** and press **Self-Healing Supply Chain**. Watch the map light up and open an agent to read its log.
3. **Live External:** send the sample event above (or run `fake_agent.py`), then switch to **Live External** and watch new agents appear.
4. **Control:** click **Pause** on an agent, then read its control state from `/api/v1/agents/<id>/control`.
5. **Approvals:** call `request_approval` from the SDK and press **Approve** on the dashboard card.
6. **AI Builder:** ask Neural Core for "an automation that emails me when stock is low" and paste the result into the editor.

---

## 🔐 Safety, Security & Risk Mitigation

| Risk | What could go wrong | What Synapse does |
|---|---|---|
| **Strangers sending fake events** | Dashboard filled with noise | Every event needs a key from `SYNAPSE_API_KEYS` |
| **Anyone using the kill button** | Agents stopped by the wrong person | `DASHBOARD_AUTH_TOKEN` and `DASHBOARD_AUTH_REQUIRED` protect operator actions |
| **Other websites calling the server** | Browser-based abuse | CORS limited to `ALLOWED_ORIGINS` |
| **An agent that makes things up** | Wrong output goes unnoticed | HRS scoring, warnings and auto-pause at 0.85 |
| **Runaway costs** | A silent loop burns money | Per-agent cost and token tracking, plus approval cards for big actions |
| **Synapse unreachable** | The monitored app breaks | The SDK is designed to log a warning and carry on rather than crash your agent |
| **Secrets in the repo** | Leaked keys | `.env` is ignored and `.env.example` holds placeholders only |

---

## ⚠️ Key Assumptions & Limitations

### Assumptions
1. **Agents report honestly:** Synapse can only see what an agent sends. It does not look inside your code.
2. **Control is cooperative:** pause and kill work because the SDK checks the control state. An agent that never checks cannot be stopped from here.
3. **A score is a signal, not a verdict:** a high HRS means "look at this", not "this is false".

### Limitations
* **Hallucination scoring is heuristic.** Tier 1 uses telemetry, not meaning, and its thresholds are tuned by hand rather than learned from labelled data. Expect some false alarms and some misses.
* **The demo agents are simulated.** The built-in swarm and its scenarios use scripted timings, not real models, unless you add a Gemini key.
* **State is partly in memory.** The live agent registry resets if the server restarts, unless Supabase storage is configured.
* **Free hosting sleeps.** The deployed backend can take up to a minute to wake after being idle.
* **Python only, for now.** There is a Python SDK today. Other languages can use the plain HTTP API.
* **One dashboard for everyone who signs in.** There is no per-user separation of projects yet.

---

## ✅ Project Status

- [x] **Live swarm map with animated handoffs**
- [x] **Three demo scenarios and a browser-side fallback simulator**
- [x] **Cost, token and latency tracking per agent**
- [x] **Three-tier hallucination risk score with auto-pause**
- [x] **Approvals, pause, resume, kill and restart controls**
- [x] **External agent API (v1) with key authentication**
- [x] **Python SDK and a fake-agent test script**
- [x] **Backend tests for the external agent API**
- [x] **Firebase sign-in and Supabase storage**
- [x] **AI Builder with n8n workflow generation**
- [x] **FastAPI workflow engine with cycle detection**
- [x] **Deployed on Vercel and Render**
- [ ] **JavaScript SDK and ready-made LangChain, CrewAI and AutoGen hooks** *(Roadmap)*
- [ ] **Per-user and per-project access on the dashboard** *(Roadmap)*
- [ ] **Event history that survives restarts by default** *(Roadmap)*
- [ ] **Alerts to email or Slack and budget limits** *(Roadmap)*
- [ ] **Tuning the risk thresholds against labelled examples** *(Roadmap)*

---

## 🔮 Future Scope & Extension Paths

1. **More SDKs:** a JavaScript client, and drop-in wrappers for the popular agent frameworks.
2. **Teams and projects:** separate workspaces so each team only sees its own agents.
3. **Durable history:** store every event by default and add search, filters and replay.
4. **Smarter alerts:** budget caps, anomaly alerts, and notifications in email or Slack.
5. **Better risk scoring:** collect labelled good and bad outputs and fit the thresholds to them.
6. **Approvals that block:** make approval checks easy to add around any tool call an agent makes.
7. **A cleaner demo:** a guided tour inside the app and a short walkthrough video.

---

## 🔗 Tools & References

Synapse stands on the shoulders of tools I enjoy using.

* **React Flow:** [https://reactflow.dev/](https://reactflow.dev/)
* **Socket.IO:** [https://socket.io/](https://socket.io/)
* **Vite:** [https://vitejs.dev/](https://vitejs.dev/)
* **FastAPI:** [https://fastapi.tiangolo.com/](https://fastapi.tiangolo.com/)
* **n8n:** [https://n8n.io/](https://n8n.io/)
* **Supabase:** [https://supabase.com/](https://supabase.com/)
* **Firebase Authentication:** [https://firebase.google.com/docs/auth](https://firebase.google.com/docs/auth)
* **Google Gemini API:** [https://ai.google.dev/](https://ai.google.dev/)

---

## 💬 About

Synapse is a personal side project, built for the fun of watching AI agents work together and making sure someone is always watching them. Ideas, issues and pull requests are welcome.
