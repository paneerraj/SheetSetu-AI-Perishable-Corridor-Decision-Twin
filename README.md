<div align="center">

# 🍅 SheetSetu AI

### Perishable Corridor Decision Twin

**A closed-loop post-harvest decision engine for the Krishnagiri → Hosur → Bengaluru NH-44 tomato corridor**

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-Vision-4285F4?logo=google&logoColor=white)
![Status](https://img.shields.io/badge/Status-Shadow%20Pilot%20Pending-orange)
![Results](https://img.shields.io/badge/Results-Modelled-lightgrey)

</div>

> **₹7,720 net gain per 5-ton load vs. noon dispatch (modelled) · Calibrated Q10: 2.04 · Prediction error: 14.4% → 8.9% · 15-load shadow pilot pending**

---

## Table of Contents

1. [Overview](#overview)
2. [The Problem](#the-problem)
3. [Key Results (Modelled)](#key-results-modelled)
4. [Core Capabilities](#core-capabilities)
5. [System Architecture](#system-architecture)
6. [Decision Logic](#decision-logic)
7. [The Science: Q10 Spoilage Model](#the-science-q10-spoilage-model)
8. [Dispatch Strategies](#dispatch-strategies)
9. [Bayesian Self-Learning Loop](#bayesian-self-learning-loop)
10. [Tech Stack](#tech-stack)
11. [Quickstart](#quickstart)
12. [Configuration](#configuration)
13. [Using the App](#using-the-app)
14. [Project Structure](#project-structure)
15. [Validation & Limitations](#validation--limitations)
16. [Roadmap](#roadmap)
17. [Author](#author)

---

## Overview

**SheetSetu AI** is a decision twin for Farmer Producer Organizations (FPOs) moving tomatoes along the **90.8 km Krishnagiri → Hosur → Bengaluru (NH-44)** corridor.

Instead of passively logging temperature, it fuses four live signals into **one financial dispatch verdict**:

| Signal | Source |
|---|---|
| Crate ripeness and solar glare | Smartphone photo → **Gemini Vision** (offline **HSV spectral CV** fallback) |
| Live weather along the route | **Open-Meteo** |
| Highway routing and transit time | **OSRM** |
| Spoilage kinetics | **Q10 thermal decay physics**, calibrated for the corridor |

The output is not a chart. It is a recommendation: *go now, go at 04:30, pre-cool, or divert*, with the rupee impact of each option.

---

## The Problem

Tomatoes are highly perishable, and the corridor's economics punish bad timing:

- **Heat during transit** shortens shelf life, and midday dispatch exposes crates to peak temperatures.
- **Auction timing matters.** Arriving for the early-morning peak at Bengaluru KR Market fetches better prices than arriving late.
- **Freight is expensive for small FPOs** who cannot fill a reefer on their own.
- **Existing tools only record data**; they do not tell a farmer what to do with a specific load right now.

SheetSetu AI turns crate condition, weather and route into a single decision per lot.

---

## Key Results (Modelled)

> ⚠️ All figures below are **model outputs**, not field-verified results. A **15-load shadow pilot** is planned to validate them.

| Metric | Value |
|---|---|
| Net gain per 5-ton load (04:30 cool-window dispatch vs. noon) | **+₹7,720** |
| Calibrated Q10 coefficient | **2.04** |
| RSL prediction error after Bayesian updating | **14.4% → 8.9%** |
| Pooled returning-reefer freight | **₹2.40/kg → ₹1.15/kg** (52% reduction) |
| Shelf life preserved by shade repacking | **+5.8 hrs RSL** |
| Salvage floor at Hosur Agro-Pulp Plant | **₹11/kg** |

---

## Core Capabilities

### 1. Crate Vision & Q10 Spoilage Clock
- Grades crate ripeness into `Breaker`, `Light Red / Turning` and `Full Red Ripe`, and detects solar glare exposure.
- Uses **Gemini Vision** when an API key is present, with a built-in **offline HSV spectral CV** fallback.
- Computes live **Remaining Shelf Life (RSL)** from corridor-calibrated thermal kinetics.

### 2. 4-Strategy Net Payout Optimizer (Modelled)
Compares **GO (Scheduled)**, **GO (04:30 Cool Window)**, **PRECOOL** and **DIVERT** on net payout and picks the best for each lot. See [Dispatch Strategies](#dispatch-strategies).

### 3. Interactive Time Machine & Stack Thermal Gradient
- Scrub from **0 h (farmgate)** to **+14 h (post-auction)** to watch fruit state and corridor risk evolve along NH-44.
- One-click **`▶ Run 60-second demo`** mode.
- Models vertical and edge solar heating across crate tiers and recommends shade repacking (**+5.8 hrs RSL**).

### 4. Pooled Returning Reefer Matcher
- Aggregates nearby FPO loads into **10-ton returning reefers**, cutting freight from **₹2.40/kg to ₹1.15/kg** (52%, modelled).
- Automatically routes sub-24 h lots to local salvage.

### 5. Scannable Digital Lot Passport & Voice Advisories
- Generates a live **QR Digital Lot Passport** (`/?lot=...`).
- Multilingual voice advisories in **English, Tamil and Kannada**.

### 6. Bayesian Self-Learning Loop
Updates the posterior Q10 parameter from logged arrival grades, reducing modelled RSL error from **14.4% to 8.9%**.

---

## System Architecture

```mermaid
flowchart LR
    subgraph IN["📥 Inputs"]
        A["📷 Crate photo"]
        B["🌦️ Open-Meteo<br/>live weather"]
        C["🛣️ OSRM<br/>NH-44 routing"]
        D["📋 Lot details<br/>(weight, harvest time)"]
    end

    subgraph SENSE["🔍 Sensing"]
        E{"Gemini API<br/>key available?"}
        F["Gemini Vision<br/>ripeness + glare"]
        G["HSV Spectral CV<br/>(offline fallback)"]
    end

    subgraph CORE["⚙️ Decision Core"]
        H["Q10 Spoilage Clock<br/>RSL at arrival"]
        I["4-Strategy Net Payout<br/>Optimizer"]
        J["Pooled Reefer<br/>Matcher"]
    end

    subgraph OUT["📤 Outputs"]
        K["✅ Dispatch verdict<br/>GO / PRECOOL / DIVERT"]
        L["🎫 QR Lot Passport"]
        M["🔊 EN / TA / KN<br/>voice advisory"]
        N["⏱️ Time Machine<br/>+ stack thermal view"]
    end

    subgraph LEARN["🔁 Learning"]
        O["Arrival grade log"]
        P["Bayesian Q10 update"]
    end

    A --> E
    E -- Yes --> F
    E -- No --> G
    F --> H
    G --> H
    B --> H
    C --> H
    D --> H
    H --> I
    J --> I
    I --> K
    K --> L
    K --> M
    K --> N
    K -. actual arrival .-> O
    O --> P
    P -. posterior Q10 .-> H
```

---

## Decision Logic

```mermaid
flowchart TD
    S(["🚜 New lot at farmgate"]) --> V["Grade crate:<br/>ripeness + glare"]
    V --> R["Compute RSL at arrival<br/>(weather + route + Q10)"]
    R --> Q{"Arrival RSL<br/>&lt; 24 h?"}

    Q -- Yes --> DIV["🏭 DIVERT<br/>Hosur Agro-Pulp Plant<br/>38 km, ₹11/kg floor"]
    Q -- No --> OPT["Evaluate net payout<br/>for all strategies"]

    OPT --> G1["GO — Scheduled window"]
    OPT --> G2["GO — 04:30 Cool Window<br/>arrive for 06:30 auction"]
    OPT --> PC["PRECOOL — Hosur 3 h at 13°C<br/>+ pooled returning reefer"]

    G1 --> BEST{"Highest<br/>net payout?"}
    G2 --> BEST
    PC --> BEST
    DIV --> BEST

    BEST --> VERDICT(["✅ Financial dispatch verdict"])
    VERDICT --> PASS["QR Lot Passport<br/>+ voice advisory"]
```

---

## The Science: Q10 Spoilage Model

Shelf-life consumption accelerates with temperature following a **Q10 temperature coefficient**: the factor by which the decay rate multiplies for every 10 °C rise. Remaining shelf life on arrival is:

$$
\text{RSL}_{\text{arrival}} = \text{RSL}_{20^\circ\text{C}} - \sum \Delta t \cdot Q_{10}^{\frac{T - 20}{10}}
$$

| Symbol | Meaning |
|---|---|
| $\text{RSL}_{20^\circ\text{C}}$ | Baseline shelf life at the 20 °C reference temperature |
| $\Delta t$ | Time step along the journey (hours) |
| $T$ | Effective crate temperature during that step (°C), including ambient weather and solar loading |
| $Q_{10}$ | Decay acceleration per 10 °C. Calibrated for this corridor at **2.04** |

**Reading the formula:** at 30 °C each hour consumes about 2.04 hours of reference-temperature shelf life; at 20 °C each hour consumes exactly 1 hour; at 13 °C (Hosur Cold Hub) consumption is well below 1 hour per hour.

---

## Dispatch Strategies

| Strategy | What happens | When it wins |
|---|---|---|
| **GO (Scheduled Window)** | Direct dispatch to Bengaluru KR Market at the planned time | Lot is fresh and the schedule already hits a good window |
| **GO (04:30 AM Cool Window)** | Departs at night to avoid heat and arrives for the **06:30 AM auction peak** | Hot-day forecasts; modelled **+₹7,720** per 5-ton load vs. noon dispatch |
| **PRECOOL (Hosur 3 h + Returning Reefer)** | Stops at the Hosur Cold Hub (13 °C) for 3 h, then consolidates onto a pooled returning reefer | Marginal shelf life; pooled freight cuts cost to ₹1.15/kg |
| **DIVERT (Hosur Agro-Pulp Plant)** | Local 38 km haul, no mandi queue, guaranteed **₹11/kg** salvage floor | Arrival RSL drops **below 24 h** |

---

## Bayesian Self-Learning Loop

```mermaid
flowchart LR
    A["Prior Q10"] --> B["Predict arrival RSL"]
    B --> C["Lot arrives at<br/>Bengaluru"]
    C --> D["Log observed<br/>arrival grade"]
    D --> E["Compare predicted<br/>vs. observed"]
    E --> F["Update posterior Q10"]
    F --> A
```

Each logged arrival tightens the Q10 estimate, which reduces modelled RSL error from **14.4% to 8.9%**. This loop is what the **15-load shadow pilot** is designed to exercise with real data.

---

## Tech Stack

| Layer | Technology |
|---|---|
| App framework | Streamlit (Python) |
| Vision (primary) | Google Gemini Vision |
| Vision (offline fallback) | HSV spectral computer vision |
| Weather | Open-Meteo API |
| Routing | OSRM (NH-44 corridor) |
| Spoilage model | Q10 thermal decay with Bayesian parameter updating |
| Lot identity | QR Digital Lot Passport (`/?lot=...`) |
| Languages | English, Tamil, Kannada |

---

## Quickstart

### Prerequisites
- Python 3.9+
- `pip`
- Internet access for live weather and routing (the CV fallback works offline)
- *(Optional)* a Gemini API key for multimodal grading

### Install and run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/sheetsetu-ai.git
cd sheetsetu-ai

# 2. (Recommended) create a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. (Optional) Add your Gemini API key for multimodal grading
mkdir -p .streamlit
echo 'GEMINI_API_KEY = "YOUR_API_KEY"' > .streamlit/secrets.toml

# 5. Launch the Decision Twin
streamlit run app.py
```

Then open the local URL Streamlit prints (usually `http://localhost:8501`).

---

## Configuration

| Setting | Where | Required | Notes |
|---|---|---|---|
| `GEMINI_API_KEY` | `.streamlit/secrets.toml` | No | Enables Gemini Vision grading. Without it, the app uses the offline HSV fallback |

> 🔒 **Never commit your API key.** Add `.streamlit/secrets.toml` to `.gitignore`.

---

## Using the App

1. **Upload or capture a crate photo.** Ripeness and glare are graded automatically.
2. **Enter lot details** such as weight and harvest time.
3. **Read the verdict.** The optimizer compares all four strategies and recommends one with its net payout.
4. **Explore the Time Machine.** Scrub from 0 h to +14 h, or press **`▶ Run 60-second demo`**.
5. **Check the stack thermal gradient** and follow the shade-repacking advice (+5.8 hrs RSL).
6. **Share the lot** via the QR Digital Lot Passport and play the voice advisory in English, Tamil or Kannada.
7. **Log arrival grade** to feed the Bayesian loop.

---

## Project Structure

> Indicative layout. Adjust to match your repository.

```text
sheetsetu-ai/
├── app.py                  # Streamlit entry point
├── requirements.txt        # Python dependencies
├── .streamlit/
│   └── secrets.toml        # Local secrets (not committed)
└── README.md
```

---

## Validation & Limitations

**Be transparent about what is and is not proven:**

- ✅ Q10 calibration (2.04) and Bayesian error reduction (14.4% → 8.9%) are **modelled**.
- ✅ Net-gain, freight and salvage figures are **modelled** under stated assumptions.
- ⏳ **Not yet validated in the field.** The 15-load shadow pilot is the planned validation step.
- ⚠️ The model is calibrated for **tomatoes on the Krishnagiri → Hosur → Bengaluru corridor**. Other crops or routes need recalibration.
- ⚠️ Mandi prices and auction timing vary daily; payouts are estimates, not guarantees.
- ⚠️ Live weather and routing depend on third-party APIs (Open-Meteo, OSRM) and their availability.

---

## Roadmap

- [x] Crate vision with Gemini and offline HSV fallback
- [x] Q10 spoilage clock and 4-strategy payout optimizer
- [x] Time Machine, stack thermal gradient and 60-second demo
- [x] Pooled reefer matcher and QR Digital Lot Passport
- [x] Multilingual voice advisories (English, Tamil, Kannada)
- [x] Bayesian Q10 self-learning loop
- [ ] **15-load shadow pilot** with FPOs on the corridor
- [ ] Recalibrate Q10 from real arrival grades
- [ ] Extend to additional perishables and corridors

---

<div align="center">

*Built to help farmers decide **when, where and how** to move perishables, not just record what went wrong.*

</div>
