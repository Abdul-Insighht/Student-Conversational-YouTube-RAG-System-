# AI Travel Assistant & Itinerary Planner (Streamlit + Gemini)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Plotly-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


> **Repository Note:** Although named `Student-Conversational-YouTube-RAG-System-`, the current codebase implements an **AI Travel Assistant Planner** built with **Streamlit**, **Google Gemini**, and **Plotly**.

## Overview
Interactive travel planning web application that uses Google Gemini to generate structured multi-day travel itineraries, destination recommendations, and interactive Plotly budget and schedule visualizations.

## Key Features
- **Guided Trip Planning UI**: Collects destination, dates, budget, and preferences to generate structured AI itineraries.
- **Interactive Visual Analytics**: Renders Plotly charts alongside generated travel plans.
- **Cross-Platform Launcher**: Validates environment configuration and launches Streamlit cleanly on port `8501`.

## Project Structure
```
Student-Conversational-YouTube-RAG-System-/
├── main.py            # Streamlit UI & Gemini calls
├── components.py      # Modular Streamlit UI components
├── config.py          # Configuration settings
├── utils.py           # Helper utilities
├── run.py             # Cross-platform launcher script
├── requirements.txt   # Dependencies
└── LICENSE            # MIT License
```

## Tech Stack
Python · Streamlit · Google Generative AI · Plotly · Pandas · `python-dotenv`

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Student-Conversational-YouTube-RAG-System-.git
cd Student-Conversational-YouTube-RAG-System-
pip install -r requirements.txt
# Set GEMINI_API_KEY in a local .env file (never commit real keys)
streamlit run main.py
```

## Security Note
- A `.env` file with 4 non-empty lines is currently committed in this repository; rotate any exposed API key and remove `.env` from Git tracking.

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
