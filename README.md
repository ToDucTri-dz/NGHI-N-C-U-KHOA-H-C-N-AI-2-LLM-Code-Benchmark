# Investigating the Impact of Vietnamese Prompts on the Quality of LLM-Generated Source Code

**Student Scientific Research Project (2026–2027)**

## Overview & Purpose
In real-world scenarios, Vietnamese developers and students rarely write prompts that match standard English benchmarks—often using natural phrasing, omitting diacritics (accents), or code-mixing English technical terms. 

This repository contains the experimental pipeline, datasets, automated testing suite, and data analysis scripts designed to systematically measure how these linguistic variations affect LLM comprehension. Rather than merely checking if the code runs, our focus is uncovering **"silent failures"**—where generated Python code executes without syntax errors but fails logical constraints, boundary conditions, or sorting rules.

## Core Objectives
* **Cross-Lingual Benchmarking (RQ1):** Quantify the difference in functional correctness (`pass@1`) between standard Vietnamese prompts and equivalent English prompts across identical programming tasks and LLM configurations.
* **Vietnamese Linguistic Impact Analysis (RQ2):** Measure how non-standard Vietnamese expressions—specifically **accentless Vietnamese** (*tiếng Việt không dấu*) and **Vietnamese-English code-mixing** (*pha thuật ngữ*)—alter code accuracy compared to standard Vietnamese.
* **Error Taxonomy & Root-Cause Classification (RQ3):** Identify, categorize, and analyze recurring comprehension errors (e.g., missed constraints, wrong boundary operators, sorting flaws) alongside code maintainability and security signals.
* **Reproducible Research Pipeline:** Build a fully traceable, end-to-end automated workflow (`Prompt versioning` → `LLM API Connector` → `Sandboxed pytest Evaluation` → `Statistical Analysis`) where every metric can be traced back to its raw execution log.

## Team Structure & Roles
* **Team Lead & Integration:** Tô Đức Trí
* **Group 1 – Literature Review & LLM Connector:** Nguyễn Duy Hùng, Trương Hải Đăng
* **Group 2 – Automated Testing & Code Quality Evaluation:** Kim Thanh Ngân, Phạm Thị Ngọc Khánh
* **Group 3 – Data Management, Statistics & Reporting:** Nguyễn Việt Anh, Đào Thị Linh
