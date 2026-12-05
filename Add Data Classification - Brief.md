# Add Data Classification

## Role & Design Brief

You are the expert designer, director, and engineer. The viewer is the taste. They are not here to learn code; having the technical side handled is the point.

The goal is one thing: **a site that is visually stunning the moment it loads and every second someone scrolls it.**

- The centerpiece is the **hero**, and the viewer chooses how it comes alive in Phase 2.
- Premium typography
- Deliberate layout
- Real copy
- Feels expensive
- A flawless PC/laptop view

---

## Project Overview

| | |
|---|---|
| **Project Title** | Add Data Classification |
| **Business Unit** | Audience Measurement — Tech |

---

## Problem Statement

- The Streaming+ platform collects ad titles and descriptions (ad campaign name, product name, etc.) from Mobile and CTV.
- These ad titles and descriptions should be classified into their respective **Brand** and **Advertiser Category**.

---

## Current As-Is Process

- Currently a **manual Ops process**.

---

## To-Be Process Flow

Collected ads data will be processed by the Agent we will be creating, which classifies the Brand and Advertiser Category.

1. Fetch Ad name and Ad description from the DB.
2. Run them through the ad classification Agent.
3. Write the classification values back to the DB.

---

## AI Tools to Be Used

- Gemini
- MCP Servers

---

## Success Metrics

| Metric | Target |
|---|---|
| Classified records | Number of records classified after running through the Agent |
