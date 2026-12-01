# 🐾 PawPal+

**A pet-care planner that builds a realistic daily schedule from your pets' tasks, your priorities, and the time you actually have.**

Built for CodePath's AI110 (Applied AI) course. PawPal+ is a Streamlit app backed by an object-oriented scheduling engine: it fits the most urgent tasks into your available minutes, flags overlapping tasks with a suggested free slot, and automatically re-queues recurring care like daily walks.

![PawPal+ showing a conflict warning and a generated schedule](assets/screenshot.jpg)

## What it does

- **Pets and tasks:** add pets (age is computed from birthday) and tasks with duration, priority, optional start time, and daily/weekly repeats.
- **Smart scheduling:** plans by priority, then deadline, then shortest duration, within a hard time budget, and lists what didn't fit.
- **Conflict detection:** flags overlapping timed tasks across pets and suggests the next free slot; never crashes on bad time data.
- **Recurring tasks:** completing a daily or weekly task queues the next one, without duplicates.
- **Filtering and sorting:** by pet, by status, or by time of day.
- **Tested:** 37 pytest tests covering scheduling, conflicts and recurrence.

## Tech stack

Python (dataclasses, OOP) · Streamlit · pandas · pytest · Mermaid UML ([class diagram](diagrams/uml_final.mmd))

## How I used Claude Code

I used Claude Code as a design reviewer and debugging partner. After drafting my UML, I had it look for gaps: it found missing relationships (tasks weren't linked to pets, food wasn't linked to the pet it feeds) and logic problems (age and birthday drifting out of sync, a `print()` method shadowing the built-in). I used it to refactor the class design and improve the scheduling logic. When I didn't fully understand a suggestion I looked for an approach I could explain, and I verified everything by testing the app live and writing test cases. Full notes are in [reflection.md](reflection.md).

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py    # web app
python main.py          # CLI demo
pytest                  # 37 tests
```

The original assignment brief and my walkthrough are in [ASSIGNMENT.md](ASSIGNMENT.md).
