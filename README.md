# AI Travel Assistant & Itinerary Planner (Streamlit + Gemini)

> **Repository Note:** Although this repository is named `Student-Conversational-YouTube-RAG-System-`, its current codebase (`main.py`, `run.py`, `components.py`, `config.py`, `utils.py`) implements an **AI Travel Assistant Planner** built with **Streamlit**, **Google Gemini**, and **Plotly**.

## Overview
Interactive travel planning web application that uses Google Gemini to generate structured multi-day travel itineraries, destination insights, and interactive Plotly budget/schedule visualizations.

## Key Features
- **Guided Streamlit Interface (`main.py`, `components.py`)**: Collects destination, dates, budget, and travel preferences to produce structured AI itineraries.
- **Interactive Visual Analytics (`plotly`)**: Renders visual breakdowns alongside generated plans.
- **One-Command Launcher (`run.py`, `run.bat`, `setup.sh`)**: Checks dependencies, validates `.env` configuration, and starts Streamlit on port `8501`.

## Project Structure
```
Student-Conversational-YouTube-RAG-System-/
├── main.py            # Streamlit AI Travel Assistant Planner UI & Gemini calls
├── components.py      # Modular Streamlit UI components
├── config.py          # Configuration settings
├── utils.py           # Helper utilities
├── run.py             # Cross-platform launcher script
├── requirements.txt   # Dependencies (streamlit, google-generativeai, plotly, pandas)
├── setup.sh / run.bat # Environment setup & startup scripts
└── LICENSE            # MIT License
```

## Tech Stack
Python · Streamlit · Google Generative AI (`google-generativeai`) · Plotly · Pandas · `python-dotenv`

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Student-Conversational-YouTube-RAG-System-.git
cd Student-Conversational-YouTube-RAG-System-
pip install -r requirements.txt
# Set GEMINI_API_KEY in a local .env file (never commit real keys)
streamlit run main.py
# Or use the launcher:
python run.py
```

## Security Note
- A `.env` file with 4 non-empty lines is currently tracked in this repository; rotate any exposed API key and remove `.env` from Git tracking (`git rm --cached .env`).

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
