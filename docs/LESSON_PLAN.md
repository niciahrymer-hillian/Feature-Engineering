# 📖 Lesson Plan — Feature-Engineering

> **Chain R — Data Science & Statistics** | Where model performance actually comes from: encoding, scaling, interactions, time-based features — and avoiding leakage.

## What This Project Is

Build the features that actually drive model performance — encoding, scaling, interactions, time-based features — while hunting relentlessly for leakage.

## Learning Objectives

By the end I can:

1. Encode categorical variables appropriately for the model in use.
2. Decide when scaling matters and when it is irrelevant.
3. Construct interaction features that capture non-additive effects.
4. Build lag and rolling features without leaking the future.
5. Detect and eliminate **target leakage** and train/test contamination.
6. Drop features that add noise rather than signal.

## Software You Will Use

- Python: pandas, scikit-learn.
- category_encoders.
- feature-engine (optional).

## Build Order

1. Establish a baseline model on raw features.
2. Add encodings; measure the change.
3. Add domain-driven features and measure again.
4. Build time-based features with strictly past-only windows.
5. Deliberately introduce leakage; observe the impossible score.
6. Remove it, then prune features that do not help.

## Common Mistakes to Avoid

- Fitting a scaler or encoder on the full dataset before splitting.
- Target encoding without cross-fold isolation.
- Using a future-looking aggregate as a feature.
- Adding features that improve validation but not test performance.
- Assuming more features is better.

## Check Your Understanding

The quiz covers fit-on-train-only, target-encoding leakage, time-window correctness, and recognising a suspiciously good score.

## Why This Matters (Industry Application)

This is the highest-leverage skill in applied ML and the one where domain expertise converts directly into
model performance. Interviewers ask about leakage specifically because catching it demonstrates real
experience rather than tutorial familiarity.

## Reflection Questions

- Which domain feature from your own experience would a general-purpose data scientist never think to build?
- What is your checklist for catching leakage before you trust a result?
