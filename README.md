# Meal Builder

A lightweight Python desktop app for logging and managing a food list with local SQLite persistence.

## What it does
- Add food items via a simple `PySimpleGUI` input window.
- Persists your list locally in a SQLite database (`names.db`).
- Supports clearing the entire list and reloading saved items automatically on launch.

## How to run
Install `PySimpleGUI` if needed, then run:

```bash
python3 meal_builder.py
