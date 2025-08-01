# 🧠 Widget Suggester Chatbot

This project is a lightweight, interactive chatbot designed to help users find matching widgets from a CSV report using fuzzy string matching. It reads widget data, parses embedded JSON fields, and uses natural language input to suggest relevant widgets.

---

## 🚀 Features

- 📥 Reads CSV data from a report
- 🧠 Uses [RapidFuzz](https://github.com/maxbachmann/RapidFuzz) for fast fuzzy string matching
- 💬 Interactive chatbot-style interface in Jupyter
- 🧰 Parses complex JSON fields from within CSV
- 📋 Outputs matching widgets with key info like `WIDGET_ID` and `WIDGET_DATA`

---

## 🗂️ Dataset

**File Used**: `Report Configuration automation - Selected report.csv`

Expected columns:
- `WIDGET_ID`
- `WIDGET_DATA` (JSON format)
- `Widget discription` (note: spelling appears to be as-is in source)
