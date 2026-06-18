# Welcome to your organization's

# 🚚 ProfitPilot AI — MVP Master Document
> *"Help small trucking companies maximize profit, not revenue."*
> Buildathon Dallas · June 18–19, 2026

---

## 📌 Table of Contents
1. [Project Summary](#1-project-summary)
2. [Agent Architecture](#2-agent-architecture)
3. [Agent 1 — Prompt Analyser](#3-agent-1--prompt-analyser)
4. [Agent 2 — Memory Agent](#4-agent-2--memory-agent)
5. [Agent 3 — Code Builder Agent](#5-agent-3--code-builder-agent)
6. [Data Pipeline Design](#6-data-pipeline-design)
7. [Profit Formula Engine](#7-profit-formula-engine)
8. [MVP Feature Checklist](#8-mvp-feature-checklist)
9. [18-Hour Build Timeline](#9-18-hour-build-timeline)
10. [Credit Stack Allocation](#10-credit-stack-allocation)
11. [Repository Structure](#11-repository-structure)
12. [Demo Script for Judges](#12-demo-script-for-judges)
13. [Winning Framing](#13-winning-framing)

---

## 1. Project Summary

| Field | Detail |
|---|---|
| **Project Name** | ProfitPilot AI |
| **Problem Statement** | #6 — Trucking Load Profitability |
| **Core Insight** | 95% of carriers choose loads by gross pay, not net profit |
| **Solution** | AI agent that calculates real net profit per load, ranks options, and explains the winner |
| **Target User** | Owner-operators & small carriers (< 10 trucks) |
| **Demo Output** | Top 5 load recommendations + Top 10 market rankings + AI explanation |

---

## 2. Agent Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    USER INPUT LAYER                      │
│         Driver Location + Dataset Upload                 │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              AGENT 1: PROMPT ANALYSER                   │
│  Parses driver input → extracts location, intent,       │
│  constraints → routes to correct pipeline               │
└────────────────────┬────────────────────────────────────┘
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
┌──────────────────┐   ┌────────────────────────────────┐
│  AGENT 2:        │   │  CORE ENGINES (deterministic)  │
│  MEMORY AGENT    │   │  • Cost Engine                 │
│  Stores driver   │   │  • Deadhead Calculator         │
│  preferences,    │   │  • Profitability Scorer        │
│  past routes,    │   │  • Market Ranker               │
│  cost profiles   │   └────────────┬───────────────────┘
└──────────┬───────┘                │
           │                        │
           └──────────┬─────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│              AGENT 3: CODE BUILDER AGENT                │
│  Generates and executes profitability logic on-the-fly  │
│  Calls Featherless AI to rank + explain recommendations │
│  Calls Tavily for live fuel prices + market intel       │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                   OUTPUT LAYER                          │
│     Dashboard: Top 5 Loads + Top 10 Markets + Why       │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Agent 1 — Prompt Analyser

**Role:** The front door. Understands what the driver is asking and extracts structured data from natural language.

### What it does
- Accepts free-text input: `"I'm in Amarillo TX, need a load that keeps me in the south, short haul preferred"`
- Extracts: `{ location: "Amarillo, TX", region_preference: "south", haul_type: "short" }`
- Detects intent: load recommendation vs. market ranking vs. cost query
- Passes structured context downstream to Cost Engine + Memory Agent

### Prompt Template
```
SYSTEM:
You are a freight dispatch assistant. Extract structured information 
from a truck driver's message. Return ONLY valid JSON.

Schema:
{
  "current_location": "city, state",
  "region_preference": "any | south | northeast | midwest | west",
  "haul_preference": "short (<300mi) | medium (300-700mi) | long (>700mi) | any",
  "avoid_states": ["list of states to avoid"],
  "intent": "load_recommendation | market_ranking | cost_query"
}

USER INPUT: {driver_message}
```

### Implementation (Python)
```python
# services/prompt_analyser.py

import json
from services.llm_client import call_featherless  # or call_openai

def analyse_driver_prompt(raw_input: str) -> dict:
    """
    Takes raw driver text, returns structured context dict.
    Falls back to defaults if extraction fails.
    """
    system_prompt = """You are a freight dispatch assistant. 
    Extract structured information from the driver message. 
    Return ONLY valid JSON with keys: 
    current_location, region_preference, haul_preference, avoid_states, intent"""
    
    response = call_featherless(
        system=system_prompt,
        user=raw_input,
        max_tokens=200
    )
    
    try:
        return json.loads(response)
    except json.JSONDecodeError:
        # Safe fallback — never crash on bad LLM output
        return {
            "current_location": raw_input,
            "region_preference": "any",
            "haul_preference": "any",
            "avoid_states": [],
            "intent": "load_recommendation"
        }
```

### Key Design Rule
> The Prompt Analyser should NEVER make profit decisions. It only parses. All math happens in the Cost Engine downstream. Keep these layers strictly separated.

---

## 4. Agent 2 — Memory Agent

**Role:** Remembers driver preferences, past loads, and cost profiles so recommendations improve over each session.

### What it stores
```json
{
  "driver_id": "uuid",
  "home_base": "Dallas, TX",
  "avg_fuel_efficiency": 6.2,
  "driver_pay_rate": 0.45,
  "insurance_per_mile": 0.08,
  "maintenance_per_mile": 0.12,
  "preferred_regions": ["south", "midwest"],
  "avoided_markets": ["Los Angeles, CA"],
  "past_loads": [
    {
      "route": "Dallas → Chicago",
      "net_profit": 1200,
      "timestamp": "2026-06-18"
    }
  ],
  "last_location": "Amarillo, TX"
}
```

### Implementation (SQLite-backed)
```python
# services/memory_agent.py

import sqlite3
import json
from datetime import datetime

DB_PATH = "data/driver_memory.db"

def init_db():
    conn = sqlite3.connect(DB_PATH)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS driver_profiles (
            driver_id TEXT PRIMARY KEY,
            profile JSON,
            updated_at TEXT
        )
    """)
    conn.commit()

def get_driver_profile(driver_id: str) -> dict:
    conn = sqlite3.connect(DB_PATH)
    row = conn.execute(
        "SELECT profile FROM driver_profiles WHERE driver_id = ?", 
        (driver_id,)
    ).fetchone()
    return json.loads(row[0]) if row else get_default_profile()

def save_driver_profile(driver_id: str, profile: dict):
    conn = sqlite3.connect(DB_PATH)
    conn.execute("""
        INSERT INTO driver_profiles (driver_id, profile, updated_at)
        VALUES (?, ?, ?)
        ON CONFLICT(driver_id) DO UPDATE SET profile=excluded.profile, updated_at=excluded.updated_at
    """, (driver_id, json.dumps(profile), datetime.now().isoformat()))
    conn.commit()

def get_default_profile() -> dict:
    return {
        "avg_fuel_efficiency": 6.5,    # mpg
        "driver_pay_rate": 0.45,        # $ per mile
        "insurance_per_mile": 0.08,
        "maintenance_per_mile": 0.12,
        "preferred_regions": [],
        "avoided_markets": []
    }
```

### How Memory improves recommendations
- First load: uses national average cost assumptions
- After 3+ loads: calibrates to THIS driver's actual cost profile
- Learns which markets they hate (e.g., always rejects LA drops)
- Makes Confidence Score more accurate over time

---

## 5. Agent 3 — Code Builder Agent

**Role:** The brain. Takes structured input from Agents 1+2, runs the profit math, calls live APIs, and generates the ranked recommendation with explanation.

### Sub-components
```
Code Builder Agent
├── Cost Engine          (pure deterministic math)
├── Deadhead Calculator  (distance API or haversine formula)
├── Market Scorer        (historical + live data via Tavily)
├── Ranking Engine       (sort by net_profit × market_score)
└── Explanation Generator (Featherless AI call)
```

### Cost Engine
```python
# services/cost_engine.py

def calculate_net_profit(load: dict, driver_profile: dict, fuel_price_per_gallon: float) -> dict:
    """
    Core profit formula. Everything is per-mile or flat.
    Returns full cost breakdown + net profit.
    """
    distance = load["distance_miles"]
    deadhead = load["deadhead_miles"]
    total_miles = distance + deadhead

    # Revenue
    gross_revenue = load["rate_offered"]

    # Costs
    fuel_cost = (total_miles / driver_profile["avg_fuel_efficiency"]) * fuel_price_per_gallon
    driver_pay = total_miles * driver_profile["driver_pay_rate"]
    insurance = total_miles * driver_profile["insurance_per_mile"]
    maintenance = total_miles * driver_profile["maintenance_per_mile"]
    toll_cost = load.get("estimated_tolls", 0)
    deadhead_cost = (deadhead / driver_profile["avg_fuel_efficiency"]) * fuel_price_per_gallon

    total_cost = fuel_cost + driver_pay + insurance + maintenance + toll_cost + deadhead_cost

    net_profit = gross_revenue - total_cost

    return {
        "gross_revenue": round(gross_revenue, 2),
        "fuel_cost": round(fuel_cost, 2),
        "driver_pay": round(driver_pay, 2),
        "insurance": round(insurance, 2),
        "maintenance": round(maintenance, 2),
        "toll_cost": round(toll_cost, 2),
        "deadhead_cost": round(deadhead_cost, 2),
        "total_cost": round(total_cost, 2),
        "net_profit": round(net_profit, 2),
        "profit_per_mile": round(net_profit / distance, 3) if distance > 0 else 0
    }
```

### Deadhead Calculator
```python
# services/deadhead_calculator.py
# Uses haversine formula — no external API needed, no cost, always works

import math

CITY_COORDINATES = {
    "Dallas, TX": (32.7767, -96.7970),
    "Chicago, IL": (41.8781, -87.6298),
    "Houston, TX": (29.7604, -95.3698),
    # Load from data/city_coords.json for full dataset
}

def haversine_miles(city_a: str, city_b: str) -> float:
    lat1, lon1 = CITY_COORDINATES.get(city_a, (0, 0))
    lat2, lon2 = CITY_COORDINATES.get(city_b, (0, 0))
    
    R = 3958.8  # Earth radius in miles
    phi1, phi2 = math.radians(lat1), math.radians(lat2)
    dphi = math.radians(lat2 - lat1)
    dlambda = math.radians(lon2 - lon1)
    
    a = math.sin(dphi/2)**2 + math.cos(phi1)*math.cos(phi2)*math.sin(dlambda/2)**2
    return R * 2 * math.atan2(math.sqrt(a), math.sqrt(1 - a))

def get_deadhead_miles(driver_location: str, pickup_city: str) -> float:
    """Miles driver must travel empty to reach the pickup point."""
    return haversine_miles(driver_location, pickup_city)
```

### Live Data via Tavily (fuel prices + market intel)
```python
# services/tavily_client.py

from tavily import TavilyClient

client = TavilyClient(api_key="YOUR_TAVILY_KEY")

def get_current_fuel_price(state: str = "US") -> float:
    """Fetch today's diesel price via Tavily search."""
    result = client.search(
        query=f"current diesel fuel price per gallon {state} today 2026",
        search_depth="basic",
        max_results=3
    )
    # Parse first result for price — fallback to national average $3.85
    # In production: add regex to extract $X.XX pattern
    return 3.85  # fallback; replace with parsed value

def get_market_intel(destination_city: str) -> str:
    """Get live freight market context for destination."""
    result = client.search(
        query=f"freight demand outbound loads {destination_city} trucking market 2026",
        search_depth="basic",
        max_results=2
    )
    return result["results"][0]["content"] if result["results"] else ""
```

### Explanation Generator (Featherless AI)
```python
# services/explanation_generator.py

def generate_load_explanation(top_load: dict, cost_breakdown: dict, market_intel: str) -> str:
    prompt = f"""
You are a freight dispatch expert. Explain in 3 sentences why this is the best load.
Be specific about the numbers. Do not hallucinate costs.

Load: {top_load['pickup_city']} → {top_load['dropoff_city']}
Gross Revenue: ${cost_breakdown['gross_revenue']}
Net Profit: ${cost_breakdown['net_profit']}
Deadhead Miles: {top_load['deadhead_miles']}
Destination Market Context: {market_intel}

Explain why this load was ranked #1 for this driver.
"""
    return call_featherless(system="You are a freight expert.", user=prompt, max_tokens=150)
```

---

## 6. Data Pipeline Design

```
data/
├── raw_loads.csv              ← Provided dataset (hundreds of thousands of loads)
├── city_coords.json           ← City lat/lon for deadhead calculation
├── market_scores.json         ← Pre-computed market rankings (batch job)
└── driver_memory.db           ← SQLite — driver profiles + history

Pipeline steps:
1. Ingest raw_loads.csv → pandas DataFrame
2. Filter by driver region preference (from Memory Agent)
3. Calculate deadhead_miles for each load (haversine)
4. Fetch live diesel price (Tavily — once per session, cache it)
5. Run cost_engine on every candidate load
6. Score each load: profitability_score = net_profit × market_score × (1 / deadhead_penalty)
7. Sort descending → return Top 5
8. Run explanation_generator on #1 load
9. Return structured JSON to dashboard
```

### Market Scoring (pre-computed, not live per request)
```python
# scripts/precompute_market_scores.py
# Run this ONCE at start to build market_scores.json
# Scores 0.0–1.0 based on: outbound demand, lane balance, avg rate levels

MARKET_SCORES = {
    "Chicago, IL":    0.91,
    "Dallas, TX":     0.88,
    "Atlanta, GA":    0.85,
    "Columbus, OH":   0.83,
    "Memphis, TN":    0.82,
    "Indianapolis, IN": 0.80,
    "Louisville, KY": 0.79,
    "Nashville, TN":  0.77,
    "Charlotte, NC":  0.75,
    "Kansas City, MO": 0.74,
}
```

---

## 7. Profit Formula Engine

```
Net Profit = Gross Revenue
           − Fuel Cost         [(total_miles / mpg) × fuel_price]
           − Driver Pay        [total_miles × pay_per_mile]
           − Insurance Cost    [total_miles × insurance_per_mile]
           − Maintenance Cost  [total_miles × maintenance_per_mile]
           − Toll Cost         [route-specific flat estimate]
           − Deadhead Cost     [(deadhead_miles / mpg) × fuel_price]
           × Destination Market Score [0.0–1.0 multiplier on ranking only]

Profitability Score (for ranking) = net_profit × market_score × (1 - deadhead_penalty)
deadhead_penalty = min(deadhead_miles / 500, 0.5)   ← caps at 50% penalty
```

**Important:** Net Profit is displayed in dollars. Market score only affects RANKING, not the dollar display. Never confuse the two.

---

## 8. MVP Feature Checklist

| # | Feature | Build It? | Owner | ETA |
|---|---|---|---|---|
| F1 | Enter driver location | ✅ YES | Frontend | Hour 12 |
| F2 | Upload/load freight dataset | ✅ YES | Backend | Hour 3 |
| F3 | Calculate profitability score | ✅ YES | Cost Engine | Hour 6 |
| F4 | Recommend Top 5 loads | ✅ YES | Ranking Engine | Hour 8 |
| F5 | Display Top 10 trucking markets | ✅ YES | Dashboard | Hour 14 |
| — | User accounts / auth | ❌ NO | — | — |
| — | Real load board API | ❌ NO | — | — |
| — | Mobile app | ❌ NO | — | — |
| — | Billing / payments | ❌ NO | — | — |

**Rule:** If it's not in F1–F5, it does not get built during the hackathon.

---

## 9. 18-Hour Build Timeline

| Hours | Task | Who | Key Output |
|---|---|---|---|
| 0–1 | Dataset exploration + schema mapping | Data Eng | Know your columns |
| 1–2 | Build `city_coords.json` + test haversine | Data Eng | Deadhead calc working |
| 2–4 | Build Cost Engine + unit tests | Data Eng | `calculate_net_profit()` passing 5 tests |
| 4–6 | Build Ranking Engine + precompute market scores | Data Eng | Top 5 loads from CSV |
| 6–7 | Tavily integration — live fuel price | Data Eng | Real diesel price injected |
| 7–8 | Prompt Analyser agent (Featherless) | AI Eng | Location parsed from natural text |
| 8–9 | Memory Agent + SQLite setup | Data Eng | Driver profile saved/loaded |
| 9–10 | Explanation Generator (Featherless) | AI Eng | 3-sentence load explanation |
| 10–11 | FastAPI backend — wire all services | Backend | `/recommend` endpoint returning JSON |
| 11–13 | React dashboard — location input + Top 5 table | Frontend | Basic UI working |
| 13–14 | Top 10 Markets panel + cost breakdown card | Frontend | Full UI working |
| 14–15 | Lovable — polish UI fast | Frontend | Demo-ready look |
| 15–16 | End-to-end test with full dataset | All | Catch edge cases |
| 16–17 | Slide deck + demo script prep | All | 3-min pitch ready |
| 17–18 | Buffer / bug fixes | All | Ship it |

### ⚠️ Hard Rules
- Hours 0–9 are **backend only**. Do not touch UI until backend returns correct JSON.
- Test with 5 sample loads before testing with full dataset.
- If stuck on any step for > 45 minutes, ship a hardcoded fallback and move on.

---

## 10. Credit Stack Allocation

| Partner | Budget | How to Use It | When |
|---|---|---|---|
| **Tavily** | $2,000 | Live diesel prices + destination market search | Call ONCE per session, cache result. ~$0.01/call = 200,000 calls. Don't loop this. |
| **Featherless AI** | $25 | Prompt Analyser + Explanation Generator | Pick ONE model (Mistral-7B or LLaMA-3-8B). Budget ≈ 500–1,000 calls. |
| **Lovable** | $100 | Polish the React dashboard fast | Use after backend is working. Don't use it to build logic. |
| **Geodo** | $300 | Optional: outbound sales context / market intel prompts | Skip if short on time. Not core to MVP. |
| **GiraffyReach** | $80 | Not relevant to this problem | Skip entirely. |
| **CallFort** | $20 | Not relevant to this problem | Skip entirely. |
| **Pipecode** | $500 | Not relevant to this problem | Skip entirely. |
| **Just Videos** | Unlimited | Record and produce your demo presentation video | Use in Hour 17 for the final demo walkthrough video |

### 💡 Tavily Usage Strategy
```python
# DO THIS — cache fuel price at session start
fuel_price = get_current_fuel_price()   # 1 Tavily call
# Then pass fuel_price into ALL cost calculations in the session

# DON'T DO THIS — burns credits fast
for load in all_loads:
    fuel_price = get_current_fuel_price()  # 50,000 Tavily calls
```

---

## 11. Repository Structure

```
profit-pilot-ai/
│
├── backend/
│   ├── main.py                    # FastAPI app entry point
│   ├── routers/
│   │   ├── recommend.py           # POST /recommend endpoint
│   │   └── markets.py             # GET /markets endpoint
│   └── services/
│       ├── prompt_analyser.py     # Agent 1
│       ├── memory_agent.py        # Agent 2
│       ├── cost_engine.py         # Agent 3 — cost math
│       ├── deadhead_calculator.py # Agent 3 — distance math
│       ├── ranking_engine.py      # Agent 3 — sort + score
│       ├── explanation_generator.py # Agent 3 — LLM call
│       ├── tavily_client.py       # Live fuel + market data
│       └── featherless_client.py  # LLM wrapper
│
├── data/
│   ├── raw_loads.csv              # Provided dataset
│   ├── city_coords.json           # City lat/lon lookup
│   ├── market_scores.json         # Pre-computed market rankings
│   └── driver_memory.db           # SQLite
│
├── scripts/
│   └── precompute_market_scores.py
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── LocationInput.jsx
│   │   │   ├── LoadRecommendations.jsx
│   │   │   ├── CostBreakdownCard.jsx
│   │   │   ├── MarketRankings.jsx
│   │   │   └── AIExplanation.jsx
│   │   ├── App.jsx
│   │   └── api.js
│   └── package.json
│
├── presentation/
│   ├── demo_script.md
│   └── slides.pdf
│
├── README.md
├── MVP.md                         # This file
└── .env.example
```

---

## 12. Demo Script for Judges

**Time: 3 minutes exactly**

```
[0:00–0:20] — The Hook
"Over 95% of US trucking companies run on margins under 6%.
They lose money every time they choose a load by gross pay instead of net profit.
ProfitPilot AI fixes that."

[0:20–0:50] — Live Demo: Input
"I type: 'I'm in Amarillo TX, heading south preferred.'
The Prompt Analyser agent extracts my location and preferences."

[0:50–1:30] — Live Demo: Results
"In under 2 seconds, the system calculates net profit for every available load,
accounts for deadhead miles, fuel price — pulled live — and ranks them.
Here are my Top 5."

[1:30–2:00] — Drill into #1
"Load #1: Amarillo → Dallas. Revenue $1,800.
After fuel, driver pay, insurance, maintenance, and deadhead — net profit is $920.
The AI explains: Dallas has strong outbound demand, balanced lanes, and 
this load drops me 40 miles from my home base."

[2:00–2:20] — Top 10 Markets
"We also rank the top 10 US markets to start a carrier.
Chicago, Dallas, Atlanta top the list — based on outbound load density,
lane balance, and average rate levels."

[2:20–2:50] — The Ask / Close
"This is not a chatbot. This is a decision engine.
If a small carrier makes 3 better load decisions a week,
that's $150k additional profit per year per truck.
We built this in 18 hours. The real version integrates with live load boards.
That's ProfitPilot AI."

[2:50–3:00] — Q&A buffer
```

---

## 13. Winning Framing

### ❌ Don't say
- "We built an AI chatbot for truckers"
- "We used GPT to answer questions about loads"
- "It's like ChatGPT but for freight"

### ✅ Do say
- "We built an AI decision engine that optimizes load selection for net profit, not gross revenue"
- "Every recommendation is grounded in real math — fuel, pay, insurance, maintenance, deadhead — not a model hallucinating numbers"
- "The LLM layer explains the decision. The math layer makes the decision."
- "A carrier using this tool on 3 loads per week could recover $150k/year in otherwise-lost margin per truck"

### The Judge Test
If a judge asks "how does it calculate profit?" you should be able to point to `cost_engine.py` and walk through the formula line by line. The AI layer is the explanation, not the answer. That's what makes this credible.

---

*Built at Buildathon Dallas · June 18–19, 2026*
*ProfitPilot AI — because profit is what you keep, not what you earn.*
