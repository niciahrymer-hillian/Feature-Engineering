# Feature-Engineering

### Where model performance actually comes from: encoding, scaling, interactions, time-based features — and avoiding leakage.

![Chain R](https://img.shields.io/badge/Chain%20R-4F46E5?style=for-the-badge) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE-GPL) [![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge)](LICENSE-AGPL)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🎮 Interactive Tour](docs/interactive/index.html)

<!-- SCREENSHOT PLACEHOLDER: docs/screenshots/overview.png -->

> ⬜ **Scaffold pending.** Directory created to portfolio standard; full content (README, lesson plan, tour + quiz, skeleton code) still to be built. Part of **Chain R — Data Science & Statistics**.

## Why This Was Built

Feature engineering usually beats model selection. Swapping one algorithm for another yields small gains;
constructing a feature that actually captures the signal changes everything. That's where the domain
knowledge pays off, which is precisely where I have an advantage in real estate.

The failure mode I most want to internalize is **leakage** — accidentally giving the model information it
wouldn't have at prediction time. It produces spectacular validation scores and a useless model, and it's
easy to do without noticing.

## Why This Matters (Industry Application)

This is the highest-leverage skill in applied ML and the one where domain expertise converts directly into
model performance. Interviewers ask about leakage specifically because catching it demonstrates real
experience rather than tutorial familiarity.

## Topics Covered

| Area | What this project covers |
|------|--------------------------|
| Encoding | Categorical variables: one-hot, target, and ordinal |
| Scaling | Normalization and standardization, and when they matter |
| Interactions | Combining features to capture non-additive effects |
| Time features | Lags, rolling windows, and seasonality |
| Leakage | Target leakage and train/test contamination |
| Selection | Dropping features that add noise rather than signal |

## How This Connects

Chain R (Data Science). Follows **Exploratory-Data-Analysis**, feeds **ML-Modeling-Classic**; the production version is **Feature-Store**.

---
Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).
