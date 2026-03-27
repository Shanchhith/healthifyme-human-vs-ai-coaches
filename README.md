# Does Access to Human Coaches Lead to More Weight Loss Than AI Coaches Alone?
### Replication Package · Stanford GSB

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Method](https://img.shields.io/badge/Method-Propensity%20Score%20Matching-green.svg)]()
[![Status](https://img.shields.io/badge/Status-Journal%20Replication-orange.svg)]()

## Overview

This repository contains the full replication package for a causal study of whether access to **human coaching** on the HealthifyMe weight-loss platform produces meaningfully greater weight loss outcomes than using **AI coaching alone**.

The core identification challenge: users who upgrade to human coaches are not randomly assigned — they self-select. We address this using **Propensity Score Matching (PSM)** to construct a valid comparison group of AI-only users with similar pre-treatment characteristics.

## Method

Raw platform data → Cleaning & feature engineering → Propensity score estimation (logistic regression) → 1:1 nearest-neighbour matching (Mahalanobis / KD-tree) → Balance checks (KS test, standardised differences) → OLS regressions on matched sample → Robustness checks

**Treatment:** Access to human coach (AI + Human) vs AI-only
**Outcomes:** Weight loss (kg), weight loss fraction, goal attainment, weekly food logs, weekly exercise logs
**Matching covariates:** Age, height, starting weight, BMI, gender, goal type, pre-treatment engagement

## Reproducing the Results

1. Clone the repo: git clone https://github.com/Shanchhith/healthifyme-human-vs-ai-coaches.git
2. Install dependencies: pip install -r requirements.txt
3. Open and run all cells: notebooks/HealthifyMe_Replication_Package.ipynb

The notebook auto-detects the package root — no path editing needed.

## Repository Structure

notebooks/ — full analysis pipeline
data/raw/ — raw replication CSVs
data/derived/ — matched analysis datasets
outputs/tables/ — paper-numbered tables
outputs/figures/ — paper-numbered figures

## Author

Shanchhith Singh Nayak — Pre-Doctoral Research Associate, Stanford GSB
shanchhithsingh@gmail.com · github.com/Shanchhith
