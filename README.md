# Heal Hub

> **Note:** This is v1 — a lightweight personal experiment exploring Ayurvedic wellness
> content via a simple Python app. Rebuilt as [Heal Hub 2.0](https://github.com/Sanjanars37/Heal_Hub-2.0)
> with a full-stack architecture after identifying the limits of this approach.

---

A personal learning project exploring traditional Indian Ayurveda through recipes, yoga, daily routines, and lifestyle practices.

## What it does

- Ayurvedic-inspired recipes (easy, everyday ingredients)
- Yoga asanas for general wellness, especially mild body aches
- Basic dosha questionnaire
- Daily and seasonal routine suggestions
- Summaries drawn from classical texts (Charaka Samhita, etc.)

## Tech stack

| Layer | Technology |
|---|---|
| App | Python |
| Interface | Streamlit |
| Logic | Rule-based keyword matching |

## How to run locally

```bash
pip install -r requirments.txt
streamlit run app.py
```

## Why I rebuilt it

v1 taught me how to structure domain knowledge into a functional app, but the architecture had clear limits — no real backend, no database, no separation of concerns. That led directly to [Heal Hub 2.0](https://github.com/Sanjanars37/Heal_Hub-2.0), which rebuilds this with FastAPI, React, and PostgreSQL.

## Disclaimer

This is an educational and personal wellness project only. It is not medical advice, does not diagnose or treat any condition, and is not a substitute for professional healthcare. Always consult a qualified doctor or Ayurvedic practitioner for health concerns.
