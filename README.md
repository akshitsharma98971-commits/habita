# Habita SLM

**Habita SLM** is a domain-specific Small Language Model (SLM) built as a lightweight, privacy-first AI habit coach. Grounded in behavioral psychology and habit-formation research, Habita parses natural-language daily check-ins, tracks routine consistency, identifies behavioral friction points, and generates tailored micro-adjustments—without the latency or cloud overhead of massive general-purpose LLMs.

---

## Core Capabilities

* **Natural-Language Check-ins:** Log daily habits conversationally (e.g., *"Skipped my evening workout—had midterms and got back late"*). Habita extracts structured progress, mood, and context automatically.
* **Adaptive Behavioral Coaching:** Dynamically adjusts habit difficulty, cues, and recovery strategies based on missed streaks, energy levels, and schedule disruptions rather than rigid reminders.
* **Evidence-Grounded Training Corpus:** Fine-tuned and evaluated against peer-reviewed behavioral science, habit-loop literature, and clinical habit-formation frameworks.
* **Local-First & Lightweight:** Compact footprint designed for fast local/edge inference and complete user privacy.

---

## Repository Structure

```text
habita/
├── atomic.txt                 # Extracted behavioral habit-loop & micro-habit reference notes
├── habits-neal2015.pdf        # Research paper: Habit formation, context cues & automaticity (Neal et al., 2015)
├── healthcare-12-02488.pdf    # Clinical/behavioral health habit-building study
├── paper1.txt                 # Cleaned text corpus: "Making Health Habitual" (opportunistic habit advice)
├── paper2.txt                 # Cleaned text corpus: Behavioral psychology & routine design reference
├── paper3.txt                 # Cleaned text corpus: Habit maintenance & streak-recovery literature
└── README.md                  # Project overview and setup guide
