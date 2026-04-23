# 🧠 MerchAI — Autonomous AI Merchandising Agent
## Product Requirements Document (PRD)

---

## 📌 1. Overview

**MerchAI** is an AI-powered merchandising decision system that analyzes retail data and generates actionable business decisions such as product promotions, discounts, and bundling strategies.

Unlike traditional dashboards, MerchAI acts as an **intelligent agent** that not only analyzes data but also recommends **what actions to take**, enabling faster and smarter retail decision-making.

---

## 🎯 2. Objective

Build a **web-based AI agent application** that:

- Accepts retail product data (views, sales, inventory, price, category, margin)
- Uses an LLM (via Groq) to analyze patterns and market signals
- Generates structured, prioritized merchandising decisions with confidence scores
- Displays results in a professional dashboard UI (React + Tailwind)
- Supports human approval workflow for decision execution
- Tracks decision history and outcomes over time

---

## ❗ 3. Problem Statement

Retail merchandising decisions today are:

- Manual and intuition-driven
- Slow to respond to changing trends
- Difficult to scale across large product catalogs

### Impact:
- Lost revenue opportunities
- Overstock and understock issues
- Poor product visibility
- Low conversion rates

---

## 👥 4. Target Users

- **Head of Merchandising** — strategic decision-maker who needs a high-level view of recommendations and their projected impact
- **Senior Merchandisers** — category experts who evaluate, approve/reject, and fine-tune AI-generated actions
- **Merchandising Analysts** — data-driven team members who monitor trends, review decision history, and measure outcome effectiveness
- **E-commerce Directors** — stakeholders who need visibility into what actions are being taken and why

---

## 💡 5. Solution

MerchAI introduces a **single intelligent agent** that:

1. Ingests product and performance data
2. Applies reasoning using an LLM (Groq)
3. Generates actionable decisions
4. Displays them in a user-friendly interface

---

## 🚀 6. Key Features (MVP)

### 6.1 Run Agent
- User clicks a button to trigger analysis

### 6.2 AI Decision Engine
- Processes product data including views, sales, inventory, price, category, and margin
- Identifies patterns such as:
  - High views, low sales (conversion gap)
  - High inventory, low demand (overstock risk)
  - Low margin products dragging category performance
  - Potential product bundles based on category affinity
  - Price optimization opportunities based on demand signals

### 6.3 Decision Output
Each decision includes:
- **Action** (PROMOTE / DISCOUNT / BUNDLE / REPRICE / DELIST)
- **Product Name**
- **Category**
- **Priority** (HIGH / MEDIUM / LOW)
- **Confidence Score** (0–100%)
- **Reason** — clear business rationale for the decision
- **Estimated Impact** — projected revenue or inventory change

### 6.4 Sample Output

```json
[
  {
    "action": "PROMOTE",
    "product": "Running Shoes",
    "category": "Footwear",
    "priority": "HIGH",
    "confidence": 92,
    "reason": "High views (1200) but only 12.5% conversion rate — well below category average of 25%",
    "estimated_impact": "+18% conversion with homepage placement"
  },
  {
    "action": "DISCOUNT",
    "product": "Winter Jacket",
    "category": "Outerwear",
    "priority": "MEDIUM",
    "confidence": 78,
    "reason": "300 units in stock with declining demand trend over 4 weeks",
    "estimated_impact": "Clear 40% of excess inventory within 2 weeks at 20% discount"
  },
  {
    "action": "REPRICE",
    "product": "Yoga Mat",
    "category": "Fitness",
    "priority": "LOW",
    "confidence": 65,
    "reason": "Current margin at 15% — below category target of 25%. Price elasticity suggests room for increase",
    "estimated_impact": "+10% margin improvement with <5% volume loss"
  }
]
```

### 6.5 Human-in-the-Loop Approval
- Each decision can be **Approved**, **Rejected**, or **Modified** by the merchandiser
- Approved decisions are logged with the approver and timestamp
- Rejected decisions require a reason (feeds back into agent learning)

### 6.6 Decision History & Tracking
- Dashboard view of all past decisions and their statuses (Pending / Approved / Rejected / Executed)
- Filter by category, action type, date range, and priority

---

## 🔄 7. User Flow

1. User opens the web application
2. Clicks **Run Agent**
3. Frontend sends request to backend API
4. Backend:
   - Sends data to Groq LLM
   - Receives structured decisions
5. UI displays decisions as cards

---

## 🏗️ 8. System Architecture

Frontend (React + Tailwind CSS)  
↓  
Fetch API Call  
↓  
Backend (FastAPI)  
↓  
Groq LLM API  
↓  
Decision Generation  
↓  
JSON Response  
↓  
Frontend Rendering  

---

## ⚙️ 9. Tech Stack

### Frontend
- React
- Tailwind CSS

### Backend
- FastAPI (Python)

### AI Layer
- Groq API
  - Models:
    - llama3-70b
    - mixtral

### Data Source
- Static JSON dataset (for MVP)

---

## 🔌 10. API Design

### Endpoint: POST /run-agent

#### Request Body:
```json
{
  "products": [
    {
      "name": "Running Shoes",
      "category": "Footwear",
      "views": 1200,
      "sales": 150,
      "inventory": 300,
      "price": 89.99,
      "margin": 0.35
    }
  ]
}
```

#### Response:
```json
{
  "decisions": [
    {
      "action": "PROMOTE",
      "product": "Running Shoes",
      "category": "Footwear",
      "priority": "HIGH",
      "confidence": 92,
      "reason": "High views but only 12.5% conversion — below category average",
      "estimated_impact": "+18% conversion with homepage placement"
    }
  ]
}
```

### Endpoint: POST /decisions/{id}/approve

Approve or reject a decision with optional notes.

### Endpoint: GET /decisions/history

Returns paginated decision history with filters (category, action, status, date range).
```

---

## 🧠 11. LLM Prompt Design

You are a senior AI merchandising strategist working for a top retail team.

Given product data:
- views, sales, inventory, price, category, margin

Analyze the data and generate prioritized decisions:
- PROMOTE (high views, low conversion — needs visibility push)
- DISCOUNT (high inventory, declining demand — clear excess stock)
- BUNDLE (complementary products within or across categories)
- REPRICE (margin below category target, or price elasticity opportunity)
- DELIST (persistent low performance across all signals)

For each decision, provide:
- action, product, category, priority (HIGH/MEDIUM/LOW), confidence (0-100), reason (specific data-backed rationale), estimated_impact

Return only valid JSON array. Prioritize decisions by potential revenue impact.

---

## 🎨 12. UI Requirements

### Layout

#### Header
- Title: "MerchAI Dashboard"
- Summary bar: total pending decisions, approval rate, top category needing attention

#### Main Section
- "Run Agent" button with loading indicator
- Filter controls: category, action type, priority, confidence threshold

#### Results Section
- Decision cards displaying:
  - Action badge (color-coded: PROMOTE=blue, DISCOUNT=orange, BUNDLE=purple, REPRICE=green, DELIST=red)
  - Product name and category
  - Priority indicator and confidence score bar
  - Reason with key data points highlighted
  - Estimated impact
  - Approve / Reject / Modify buttons

#### Decision History Section
- Table view of past decisions with status, approver, and timestamp
- Filters and search

---

## 📊 13. Success Metrics

- Agent generates accurate, data-backed recommendations with measurable rationale
- Response time < 5 seconds
- Confidence scores align with decision quality (validated by merchandising experts)
- Decision approval rate > 70% (indicates agent recommendations are trustworthy)
- UI enables quick decision-making — approve/reject within seconds
- Smooth end-to-end demo experience

---

## 🗓️ 14. Timeline

### Day 1–2
- Backend setup
- Groq integration

### Day 3
- Prompt engineering
- Agent logic

### Day 4
- Frontend UI

### Day 5
- Integration & testing

---

## 🔮 15. Future Enhancements

- Multi-agent orchestration (LangGraph)
- Real-time data streaming
- Automated execution of decisions
- Email/Slack approval workflows
- Personalization per user segment

---

## 🧨 16. Innovation Statement

MerchAI transforms merchandising from a **manual, analytics-driven process** into an **autonomous AI-powered decision system** with the potential for real-time execution and human oversight.

---

## 🎤 17. Demo Pitch (1-Line)

"MerchAI is not just an analytics tool — it’s an intelligent agent that makes real merchandising decisions."
