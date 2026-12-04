# FoodLoop AI — Smart Food Rescue & Waste Prediction Platform

Live Demo : https://ai-food-distribution-system-sz9f4lbappkkjugcmqnrxc5.streamlit.app/

Video : https://youtu.be/7CiCKD2CUwI

FoodLoop AI is an intelligent food rescue and surplus management ecosystem that forecasts excess food before it occurs and coordinates real-time dispatch to nearby food banks, shelters, and community kitchens.

## Inspiration

Massive amounts of edible food go to waste daily across restaurants, supermarkets, hostels, and catering services. Meanwhile, local food banks, shelters, and community kitchens constantly struggle with supply shortages and unpredictable donations.

The underlying problem isn't a lack of food—it's a massive *coordination and prediction failure*. Traditional food donation relies on manual, reactive phone calls, which often results in cooked food spoiling before it can be collected. We built **FoodLoop AI** to transform food rescue from a reactive hassle into an automated, data-driven pipeline that predicts excess food before it occurs and routes it to nearby organizations in real time.

## What It Does

FoodLoop AI automatically balances food excess with community demand across five core capabilities:

* **Predictive Surplus Engine:** Forecasts potential end-of-day surplus inventory from historical prep vs. sales data.
* **Perishability Categorization:** Classifies food into urgency tiers based on safety shelf-life (for example, hot meals within a 3-hour window vs. shelf-stable bakery items).
* **Geospatial & Urgency Matching:** Matches donors with eligible recipients using geodesic distance matrices and real-time shelter demand.
* **Autonomous AI Agent Orchestration:** Coordinates multi-donor to multi-recipient dispatch plans, portion splits, and route priorities.
* **Real-Time Analytics Dashboard:** Tracks total rescued volume, demand fulfillment rates, and estimated carbon offset ($\text{CO}_2\text{e}$).

## System Architecture

```text
POS / Prep vs. Sales Logs
          │
          ▼
Scikit-learn & XGBoost ──► Surplus Forecast & Perishability Tier
          │
          ▼
     FastAPI APIs ◄──────► PostgreSQL (Donors, Demand, Logs)
          │
          ▼
LangGraph + Geopy ───────► Multi-Shelter Batch Split & Route Priority
          │
          ▼
Streamlit + Plotly ──────► Live Dispatch & CO2e Analytics Dashboard
```

## Built With

* **Scikit-learn & XGBoost** — Predictive surplus inventory forecasting from historical prep vs. sales patterns.
* **LangGraph** — Stateful multi-step AI agent orchestration, dynamic batch splitting, and supply-demand balancing.
* **Geopy** — Geodesic distance matrix calculations and urgency-aware routing priorities.
* **FastAPI** — Asynchronous backend APIs connecting ML inference, agent workflows, and dispatch endpoints.
* **PostgreSQL** — Persistent storage for donor profiles, recipient demand, and transaction logs.
* **Streamlit & Plotly** — Interactive analytics dashboard and real-time rescue and carbon-offset visualizations.

## Challenges We Ran Into

* **Perishability vs. Proximity Trade-Offs:** Balancing distance against strict expiry windows required tuning dispatch priorities so fast-perishing items (such as hot meals) are prioritized without inflating transit times.
* **Dynamic Demand Splitting:** Large catering surpluses (such as 110 servings) can exceed single-shelter capacity, requiring iterative multi-shelter batch splitting based on remaining demand and route efficiency.
* **Asynchronous Orchestration:** Keeping data flowing cleanly across ML predictions, LangGraph agent steps, and FastAPI routes without introducing web latency required careful async boundaries.

## Accomplishments That We're Proud Of

* **End-to-End Autonomous Pipeline:** Routed surplus from multiple donors to nearby shelters automatically in seconds.
* **Zero-Waste Allocation in Simulations:** Achieved a 100% allocation rate across simulated multi-donor scenarios.
* **Granular Expiry-Aware Routing:** Prioritized high-risk, short-shelf-life food ahead of lower-risk shelf-stable items.

## What We Learned

* **Data Quality Drives Food Safety:** Accurate timestamps and initial shelf-life tags directly shape dispatch order.
* **Agentic Decision Making:** Stateful workflows handle shifting real-world constraints better than rigid scripts.
* **Logistical Simplification for Donors:** Low-friction surplus logging is essential for real-world adoption.

## What's Next for FoodLoop AI

* **Real-Time Volunteer & Courier Fleet Integration:** Connect Third-Party Logistics (3PL) and volunteer networks for automated pickup assignment.
* **IoT Cold-Chain & Expiry Sensors:** Track temperature and food safety conditions in transit.
* **Hyper-Local POS Integrations:** Pull sales and prep data directly from Point-of-Sale systems to automate surplus estimation.
* **Tax Invoicing & ESG Reporting:** Generate donor tax documentation and verified $\text{CO}_2\text{e}$ impact reports.
