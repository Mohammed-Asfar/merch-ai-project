# MerchAI — Node-Based Workflow Architecture

## Quick Reference for Agent Builder Challenge

---

## Complete Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           MERCHAI AGENT WORKFLOW                                │
└─────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────┐
│   NODE 1: TRIGGER     │
│   [User Action]       │
│                       │
│  User clicks          │
│  "Run Agent" button   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   NODE 2: AGENT       │
│   CONFIGURATION       │
│   [User Input]        │
│                       │
│  Optional filters     │
│  before running:      │
│  • Select categories  │
│  • Min confidence     │
│    threshold (0-100)  │
│  • Action types to    │
│    include/exclude    │
│  • Priority filter    │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   NODE 3: DATA        │
│   INPUT               │
│   [Data Source]        │
│                       │
│  Load product data    │
│  from JSON dataset    │
│  (filtered by config) │
│                       │
│  Fields per product:  │
│  • name               │
│  • category           │
│  • views              │
│  • sales              │
│  • inventory          │
│  • price              │
│  • margin             │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   NODE 4: DATA        │
│   ENRICHMENT          │
│   [Processing]        │
│                       │
│  Validate + compute   │
│  derived metrics:     │
│                       │
│  Validate:            │
│  • Required fields    │
│  • Numeric ranges     │
│  • margin between     │
│    0 and 1            │
│                       │
│  Per product:         │
│  • conversion_rate =  │
│    sales / max(views, │
│    1)                 │
│  • stock_days =       │
│    inventory / daily  │
│    sales; if 0 sales, │
│    flag no_sales      │
│  • margin_gap =       │
│    margin - category  │
│    avg_margin         │
│                       │
│  Per category:        │
│  • avg_conversion     │
│  • avg_margin         │
│  • total_inventory    │
│  • category_revenue   │
│                       │
│  Flag anomalies:      │
│  • conversion < 50%   │
│    of category avg    │
│  • stock_days > 90    │
│  • margin_gap < -10%  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   NODE 5: PROMPT      │
│   BUILDER             │
│   [Processing]        │
│                       │
│  Build structured     │
│  prompt with:         │
│                       │
│  • System role:       │
│    "Senior AI Merch   │
│     Strategist"       │
│  • Product data +     │
│    derived metrics    │
│  • Category summaries │
│  • Output JSON:       │
│    { decisions:      │
│      [...] }          │
│  • Decision schema:   │
│    action, product,   │
│    category, priority,│
│    confidence, reason,│
│    estimated_impact   │
│  • Action types:      │
│    PROMOTE, DISCOUNT, │
│    BUNDLE, REPRICE,   │
│    DELIST             │
│  • Instruction:       │
│    "Prioritize by     │
│     revenue impact"   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   NODE 6: LLM         │
│   INFERENCE           │
│   [AI / External API] │
│                       │
│  Provider: Groq API   │
│  Model: primary Groq  │
│    model from config  │
│  Fallback: secondary  │
│    Groq model         │
│                       │
│  Input: System prompt │
│    + enriched data    │
│  Output: Raw JSON     │
│    string             │
│                       │
│  Config:              │
│  • temperature: 0.2   │
│    (low = consistent) │
│  • max_tokens: 2048   │
│  • response_format:   │
│    json_object        │
│    when supported     │
│  • GROQ_API_KEY read  │
│    from server env    │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────────────────────────┐
│   NODE 7: RESPONSE PARSER + VALIDATOR    │
│   [Processing]                           │
│                                          │
│  • Parse JSON object from LLM response   │
│  • Require top-level decisions array     │
│  • Validate each decision against schema │
│  • Enforce allowed values:               │
│    - action ∈ {PROMOTE,DISCOUNT,BUNDLE,  │
│                REPRICE,DELIST}            │
│    - priority ∈ {HIGH,MEDIUM,LOW}        │
│    - confidence ∈ [0, 100]               │
│  • Strip decisions below user's          │
│    confidence threshold (from Node 2)    │
│  • Handle malformed response → retry     │
└──────────────────────┬───────────────────┘
                       │
                       ▼
              ┌──────────────────────┐
              │   NODE 8: PRIORITY   │
              │   RANKER             │
              │   [Processing]       │
              │                      │
              │  Sort by:            │
              │  1. Priority         │
              │     (HIGH→MED→LOW)   │
              │  2. Confidence (desc)│
              │  3. Impact score     │
              │     from product +   │
              │     category metrics │
              │                      │
              │  Assign unique IDs   │
              │  Group by category   │
              │  for summary stats   │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │   NODE 9A: DECISION  │
              │   STORE              │
              │   [Storage]          │
              │                      │
              │  Save each decision: │
              │  • id                │
              │  • status: PENDING   │
              │  • run_id            │
              │  • timestamp         │
              │  • all decision      │
              │    fields            │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │   NODE 9B: API       │
              │   RESPONSE           │
              │   [Output]           │
              │                      │
              │  Return persisted    │
              │  JSON:               │
              │  {                   │
              │    summary: {...},   │
              │    decisions: [...]  │
              │  }                   │
              └──────────┬───────────┘
                         │
                         ▼
┌──────────────────────────────────────────┐
│   NODE 10: DASHBOARD RENDERING           │
│   [UI / Display]                         │
│                                          │
│  ┌─────────────────────────────────────┐ │
│  │ SUMMARY BAR                         │ │
│  │ Total: 12 │ HIGH: 4 │ Approval: 73%│ │
│  │ Top category: Footwear (5 actions)  │ │
│  └─────────────────────────────────────┘ │
│                                          │
│  ┌─────────────────────────────────────┐ │
│  │ FILTER CONTROLS                     │ │
│  │ Category ▼ │ Action ▼ │ Priority ▼ │ │
│  └─────────────────────────────────────┘ │
│                                          │
│  ┌─────────────────────────────────────┐ │
│  │ DECISION CARDS                      │ │
│  │ ┌─────────────────────────────────┐ │ │
│  │ │ 🔵 PROMOTE  │ HIGH │ Conf: 92% │ │ │
│  │ │ Running Shoes — Footwear        │ │ │
│  │ │ "12.5% conv, below 25% avg"    │ │ │
│  │ │ Impact: +18% conversion         │ │ │
│  │ │ [Approve] [Modify] [Reject]     │ │ │
│  │ └─────────────────────────────────┘ │ │
│  └─────────────────────────────────────┘ │
└──────────────────┬───────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────┐
│   NODE 11: HUMAN REVIEW                  │
│   [User Decision — 3-way branch]         │
│                                          │
│  Merchandiser reviews each decision:     │
│                                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│  │ APPROVE  │ │  MODIFY  │ │  REJECT  │ │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ │
└───────┼────────────┼────────────┼────────┘
        │            │            │
        ▼            ▼            ▼
┌────────────┐ ┌───────────┐ ┌─────────────┐
│ NODE 12A   │ │ NODE 12B  │ │  NODE 12C   │
│ APPROVE    │ │ MODIFY    │ │  REJECT     │
│            │ │           │ │             │
│ • Log      │ │ • Edit    │ │ • Log with  │
│   approver │ │   action, │ │   rejection │
│   + time   │ │   reason, │ │   reason    │
│ • Status → │ │   or      │ │ • Status →  │
│   APPROVED │ │   impact  │ │   REJECTED  │
│ • Queue    │ │ • Log     │ │ • Feeds     │
│   for exec │ │   changes │ │   back into │
│            │ │ • Status →│ │   future    │
│            │ │   APPROVED│ │   prompts   │
│            │ │ • Mark as │ │             │
│            │ │   edited  │ │             │
└─────┬──────┘ └─────┬─────┘ └──────┬──────┘
      │              │               │
      └──────────────┼───────────────┘
                     │
                     ▼
┌──────────────────────────────────────────┐
│   NODE 13: DECISION HISTORY              │
│   [Storage / Display]                    │
│                                          │
│  All decisions logged:                   │
│  • Decision ID + Run ID                  │
│  • Original recommendation              │
│  • Final status (PENDING/APPROVED/       │
│    REJECTED/EXECUTED)                    │
│  • Reviewer name + timestamp             │
│  • Modification details (if modified)    │
│  • Rejection reason (if rejected)        │
│                                          │
│  Dashboard view:                         │
│  • Table with sortable columns           │
│  • Filters: category, action, status,    │
│    date range, reviewer                  │
│  • Export to CSV                          │
│                                          │
│  Analytics:                              │
│  • Approval rate over time               │
│  • Most common rejection reasons         │
│  • Agent accuracy trend                  │
└──────────────────────────────────────────┘
```

---

## Node Details (Quick Reference Table)

| # | Node Name | Type | Input | Output | Tech |
|---|-----------|------|-------|--------|------|
| 1 | Trigger | User Action | Button click | Initiates pipeline | React |
| 2 | Agent Config | User Input | Filter selections | Config object (categories, thresholds) | React |
| 3 | Data Input | Data Source | Config + JSON file | Filtered product array | FastAPI |
| 4 | Data Enrichment | Processing | Raw products | Products + derived metrics + category stats | Python |
| 5 | Prompt Builder | Processing | Enriched data | Formatted LLM prompt | Python |
| 6 | LLM Inference | External API | Prompt | Raw JSON string | Groq API |
| 7 | Response Parser | Processing | Raw LLM output + config | Validated decision objects | Python |
| 8 | Priority Ranker | Processing | Parsed decisions | Sorted + grouped + ID'd decisions | Python |
| 9A | Decision Store | Storage | Ranked decisions | Persisted PENDING records | JSON/DB |
| 9B | API Response | Output | Persisted decisions + summary | JSON HTTP response | FastAPI |
| 10 | Dashboard Render | UI | Decision JSON | Summary bar + cards + filters | React + Tailwind |
| 11 | Human Review | User Decision | Displayed cards | Approve / Modify / Reject | React |
| 12A | Approve | Processing | Decision ID + notes | Status → APPROVED | FastAPI |
| 12B | Modify | Processing | Decision ID + edits | Status → APPROVED + edit audit | FastAPI |
| 12C | Reject | Processing | Decision ID + reason | Status → REJECTED | FastAPI |
| 13 | Decision History | Storage/Display | All decisions | Filterable history + analytics | React + FastAPI |

---

## Data Flow Between Nodes

```
NODE 1 → NODE 2
  { trigger: "run_agent" }

NODE 2 → NODE 3
  {
    config: {
      categories: ["Footwear", "Outerwear"],   // or [] for all
      min_confidence: 60,
      actions: ["PROMOTE","DISCOUNT","BUNDLE","REPRICE","DELIST"],
      priority_filter: ["HIGH", "MEDIUM"]
    }
  }

NODE 3 → NODE 4
  {
    products: [
      { name, category, views, sales, inventory, price, margin }
    ],
    config: { ... }
  }

NODE 4 → NODE 5
  {
    products: [
      { ...product, conversion_rate, stock_days, margin_gap, daily_sales, anomaly_flags[] }
    ],
    category_summaries: [
      { category, avg_conversion, avg_margin, total_inventory, category_revenue, product_count }
    ]
  }

NODE 5 → NODE 6
  {
    messages: [
      { role: "system", content: "<role + schema + action definitions>" },
      { role: "user",   content: "<enriched product data + category summaries>" }
    ],
    model: "<PRIMARY_GROQ_MODEL>",
    fallback_model: "<FALLBACK_GROQ_MODEL>",
    temperature: 0.2,
    max_tokens: 2048,
    response_format: { type: "json_object" },   // when supported by selected model
    env: ["GROQ_API_KEY"]
  }

NODE 6 → NODE 7
  { raw_response: "{ \"decisions\": [ {action, product, ...} ] }" }

NODE 7 → NODE 8
  [{ action, product, category, priority, confidence, reason, estimated_impact }]
  (validated, filtered by min_confidence)

NODE 8 → NODE 9A  (write-through persistence)
  {
    summary: { total, by_priority: {H,M,L}, by_category: {...}, by_action: {...} },
    decisions: [{ id, action, product, category, priority, confidence, reason, estimated_impact, impact_score }]
  }

NODE 9A → NODE 9B
  Persisted run + PENDING decisions

NODE 9B → NODE 10
  HTTP Response → React state update → render

NODE 10 → NODE 11
  User interaction on individual cards

NODE 11 → NODE 12A or 12B or 12C  (3-way conditional branch)
  12A: { decision_id, review_action: "APPROVE", status: "APPROVED", notes?: "..." }
  12B: { decision_id, review_action: "MODIFY", status: "APPROVED", changes: { reason?, estimated_impact?, priority? } }
  12C: { decision_id, review_action: "REJECT", status: "REJECTED", rejection_reason: "..." }

NODE 12A/12B/12C → NODE 13  (convergence)
  { decision_id, status, review_action, reviewer, timestamp, modifications?, rejection_reason? }
```

---

## Recommended API Contracts

These endpoints keep the workflow implementation aligned with the human review and history nodes:

| Endpoint | Purpose | Notes |
|----------|---------|-------|
| `POST /run-agent` | Runs Nodes 2-9 and returns persisted decisions | Request can include optional filters and confidence threshold |
| `PATCH /decisions/{id}` | Approves, modifies, rejects, or marks a decision executed | Body should include `review_action`, `status`, `notes`, and optional `changes` |
| `GET /decisions/history` | Returns decision history for Node 13 | Supports filters for category, action, status, date range, and reviewer |

Status should describe execution state (`PENDING`, `APPROVED`, `REJECTED`, `EXECUTED`). `review_action` should describe what the human did (`APPROVE`, `MODIFY`, `REJECT`) so modified approvals do not need a separate final status.

---

## Error Handling Flows

```
NODE 6 (LLM Inference)
  │
  ├──[Groq API timeout/500]──→ RETRY with same model (max 1 retry)
  │                            └──[still fails]──→ RETRY with configured fallback model
  │                                                └──[still fails]──→ ERROR to Node 10
  │
  └──[Rate limit 429]──→ WAIT (respect Retry-After header) → RETRY

NODE 7 (Response Parser)
  │
  ├──[Malformed JSON]──→ RETRY Node 6 with appended instruction:
  │                      "Your previous response was not valid JSON. Return ONLY
  │                       a JSON object with a decisions array."
  │                      └──[2nd fail]──→ ERROR to Node 10 with partial results if possible
  │
  └──[Schema violation]──→ Strip invalid decisions, proceed with valid ones
                           └──[0 valid decisions]──→ ERROR to Node 10

NODE 9A (Decision Store)
  │
  └──[Storage write fails]──→ ERROR to Node 10
                               Do not return approvable decision IDs until persistence succeeds

NODE 10 (Dashboard) — Error Display
  • Show error banner with:  "Agent encountered an issue — [Retry] [View Details]"
  • Partial results still displayed if available
```

---

## Node Types Legend

| Type | Meaning | Nodes |
|------|---------|-------|
| **User Action** | Requires human click/input to proceed | 1 |
| **User Input** | Human provides optional configuration | 2 |
| **Data Source** | Loads data from file/database | 3 |
| **Processing** | Transforms, validates, computes | 4, 5, 7, 8, 12A-C |
| **External API** | Calls third-party service (Groq) | 6 |
| **Output** | Returns data to the caller | 9B |
| **Storage** | Persists data for retrieval | 9A, 13 |
| **UI / Display** | Renders information to the user | 10 |
| **User Decision** | Conditional branch based on human choice | 11 |

---

## Key Architecture Decisions for Challenge

1. **Single Agent, Not Multi-Agent** — One LLM call analyzes all products together so it can identify cross-product opportunities (bundles, category patterns). Multi-agent adds latency without MVP benefit.

2. **Pre-LLM Enrichment (Node 4)** — Derived metrics (conversion_rate, stock_days, margin_gap) and category-level aggregations are computed in code, not delegated to the LLM. This ensures mathematical accuracy and gives the LLM richer context to reason about.

3. **3-Way Human Review** — Approve / Modify / Reject. "Modify" is critical for senior merchandisers who agree with the recommendation but want to adjust specifics (e.g., change discount % or priority). Without it, they'd reject and lose the insight.

4. **Confidence Threshold Filtering** — Users set a minimum confidence in Node 2, and low-confidence decisions are stripped in Node 7 before reaching the dashboard. Prevents noise for senior decision-makers.

5. **Write-Through Decision Store** — Node 9A persists the run and its PENDING decisions before Node 9B returns them to the dashboard. This keeps approval, rejection, modification, and history endpoints reliable because every visible decision already has a durable ID.

6. **Configurable Fallback Model Chain** — Primary Groq model → retry → fallback Groq model → error. Keeping model IDs in configuration avoids hardcoding provider-specific names while preserving resilience.

7. **Low Temperature (0.2)** — Merchandising decisions must be consistent and reproducible. Low temperature reduces creativity in favor of data-driven reliability.

8. **Category-Level Context** — Node 4 computes category summaries that are passed alongside product data, so the LLM can compare products against their category benchmarks (e.g., "conversion below category average") rather than making absolute judgments.
