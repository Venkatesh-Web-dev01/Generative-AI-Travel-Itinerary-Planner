# ✈️ Generative AI Travel Itinerary Planner

A Streamlit web app that turns a destination, budget, trip duration, and a
few preferences into a detailed, day-by-day travel itinerary — complete with
activities, food recommendations, transportation logistics, and a budget
breakdown. Refine the plan through a natural-language chat interface, then
export it as a PDF or a calendar (`.ics`) file.

<div align="center">

# ✈️ Generative AI Travel Itinerary Planner

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=black)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=black)](https://streamlit.io/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=black)](https://ai.google.dev/)

A Streamlit web app that turns a destination, budget, trip duration, and a few preferences into a detailed, day-by-day travel itinerary — complete with activities, food recommendations, transportation logistics, and a budget breakdown.

Refine the plan through a natural-language chat interface, then export it as a **PDF** or a **calendar (`.ics`)** file.

</div>

---
## 🔀 System Logic & Edge Cases

> [!NOTE]
> Built with defensive session-state handling so itinerary edits and exports stay reliable throughout a user session.

* **📅 Date & Duration Parsing:** Ensures end dates follow start dates and automatically calculates total trip duration.
* **💰 Budget Monitoring:** Dynamically compares estimated activity and accommodation costs against the target budget, displaying visual warnings when limits are exceeded.
* **💬 Incremental Refinement:** Chat edits target specific days or activities without wiping existing session data.
* **🔒 Export Guards:** Export functionalities (`PDF` / `.ics`) are conditionally enabled only after a valid itinerary payload is generated.


## Technology Stack

- **Python 3.9+**
- **Streamlit** — web interface and session state
- **Pandas** — CSV handling (sample destinations data)
- **Google Gemini API** (`google-genai` SDK) — itinerary generation & chat-based edits
- **python-dotenv** — environment variable management
- **ReportLab** — PDF generation
- **Python `datetime`** — date/time scheduling logic
- **Custom `.ics` builder** — calendar export (no extra dependency required)

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend / UI** | `Streamlit` | Web interface and session state management |
| **AI Engine** | `Google Gemini API` (`google-genai`) | Itinerary generation & chat-based edits |
| **Data Handling** | `Pandas` | CSV handling for sample destination quick-picks |
| **PDF Export** | `ReportLab` | Formatted downloadable PDF itineraries |
| **Calendar Export** | Custom `.ics` builder + `datetime` | Native calendar file generation |
| **Config** | `python-dotenv` | Environment variable management |

## Folder Structure

```
generative-ai-travel-itinerary-planner/
│
├── app.py                   # Streamlit UI and session state
├── itinerary_generator.py   # Gemini API integration + generation/modification + offline fallback
├── pdf_export.py            # PDF generation using ReportLab
├── calendar_export.py       # .ics calendar file generation
├── requirements.txt         # Python dependencies
├── .env.example             # Template for environment variables
├── README.md                # This file
│
├── data/
│   └── sample_destinations.csv   # Popular destinations used for quick-pick suggestions
│
└── output/
    └── .gitkeep                   # Keeps the (empty) output folder in git
```

## Installation

### 1. Create a virtual environment

```powershell
python -m venv .venv
```

### 2. Activate it

**Windows (PowerShell / Command Prompt):**
```powershell
.venv\Scripts\activate
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## API Key Setup

You have two options:

1. **`.env` file (recommended for local development):**
   - Copy `.env.example` to `.env`.
   - Fill in your key:
     ```
     GOOGLE_API_KEY=your_gemini_api_key
     ```
   - (Optional) set `GEMINI_MODEL` to use a different Gemini model — defaults
     to `gemini-2.5-flash`.

2. **Enter it in the app:**
   - Paste your key into the "Gemini API Key" field in the sidebar (masked,
     never written to disk or hard-coded into the source).

Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/).

If no key is available from either source, the app automatically switches
to an **offline demo generator** so the full workflow (itinerary, chat edits,
PDF, calendar) can still be tested without internet access or a key.

## Example Trip

```
Destination:        Hyderabad, India
Starting Location:  Mumbai, India
Duration:           4 days
Budget:             25,000
Travelers:          2
Interests:          Historical places, Food, Shopping, Photography, Culture
Travel Style:       Balanced
Food Preference:    Any
Transportation:     Taxi
```

After clicking **🪄 Generate My Itinerary**, you'll see a day-by-day plan
(Day 1, Day 2, ...) with morning/afternoon/evening activities, food
recommendations, transportation, a route summary, and a daily estimated
cost — followed by a full budget summary and travel tips.

Then try chatting below the itinerary:

```
You:  Make day 2 less packed.
AI:   I lightened Day 2 by replacing the evening activity with free time.

You:  Add more food spots.
AI:   I added an extra local food recommendation to the day's plan.

You:  Reduce the budget to 20,000.
AI:   I swapped in lower-cost alternatives across the itinerary to reduce the overall budget.
```

## Data Format (`data/sample_destinations.csv`)

Used only to power the optional "Popular destination" dropdown in the
sidebar — it is not required for the app to function.

```csv
destination,country,famous_for,suggested_duration_days,typical_daily_budget_inr
Hyderabad,India,"Historical places, Food, Pearls",4,6000
Goa,India,"Beaches, Nightlife, Seafood",4,7000
``

### Alternative README Content

# 🗺️ AI Travel Itinerary Planner & Assistant

An intelligent, Streamlit-based web application that transforms basic travel parameters into comprehensive, day-by-day itineraries. Powered by the Google Gemini API, this tool generates personalized schedules, manages budgets, and allows users to refine their plans via a natural-language chat interface before exporting them to PDF or a Calendar app.

## 🚀 Key Highlights
* **Dynamic Generation:** Creates detailed morning, afternoon, and evening schedules with food and transport recommendations.
* **Conversational Refinement:** Chat directly with the AI to tweak specific days or activities without regenerating the entire trip.
* **Smart Budgeting:** Automatically calculates estimated costs and flags if the itinerary exceeds the user's budget.
* **Export Ready:** Generate professional PDFs (via ReportLab) or `.ics` calendar files seamlessly.
* **Resilient Architecture:** Built-in offline fallback mode ensures the app functions perfectly for demos even without a Gemini API key.

[ User Input Form / Quick-Pick ]
               │
               ▼
   [ Streamlit Session State ] ──(Pushes Inputs)──► [ Gemini API Prompt Builder ]
                                                              │
                                                              ▼
   [ Session State (Itinerary) ] ◄──(Structured JSON/Text)── [ Gemini API Response ]
               │
    ┌──────────┼─────────────────────────┐
    ▼          ▼                         ▼
[ UI View ]  [ AI Chat Refinement Loop ]  [ Export Engine ]
               │                          ├──► PDF Export (ReportLab/fpdf)
               ▼                          └──► Calendar Export (.ics)
    [ Selective State Update ]

    Natural Language Refinement Decision Tree

    [ User Sends Chat Message ]
            │
            ▼
[ Parse Intent via Gemini ]
            │
    ┌───────┴──────────────────────────────────┐
    ▼                                          ▼
[ Partial Change ]                         [ Global Change ]
(e.g., "Swap dinner on Day 2")             (e.g., "Cut total budget by 30%")
    │                                          │
    ▼                                          ▼
Re-generate target day/activity only       Re-generate full itinerary structure
    │                                          │
    └──────────────────┬───────────────────────┘
                       ▼
             [ Update Budget Summary ]
                       │
                       ▼
        [ Update Streamlit Session State ]

.How Python Is Used Across the Project
>Web App & Session State ([app.py](https://github.com/Venkatesh-Web-dev01/Generative-AI-Travel-Itinerary-Planner/blob/main/app.py))
.Built with Streamlit to handle the UI, user inputs, chat refinements, and session state.

>AI Generation & Refinement ([itinerary_generator.py](https://github.com/Venkatesh-Web-dev01/Generative-AI-Travel-Itinerary-Planner/blob/main/itinerary_generator.py))
.Connects to the Google Gemini API (google-genai SDK) to generate/edit itineraries and provides an offline fallback generator.

>PDF Export ([pdf_export.py](https://github.com/Venkatesh-Web-dev01/Generative-AI-Travel-Itinerary-Planner/blob/main/pdf_export.py))
.Uses ReportLab to create downloadable PDF itineraries.

>Calendar Export ([calendar_export.py](https://github.com/Venkatesh-Web-dev01/Generative-AI-Travel-Itinerary-Planner/blob/main/calendar_export.py))
.Uses Python's datetime module and a custom .ics builder to export calendar events.
