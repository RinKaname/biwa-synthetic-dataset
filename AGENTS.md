# AGENTS.md — RinKaname/biwa-synthetic-dataset

> Migrated from Google Jules memories for Google Antigravity.

## Workflow & Preferences

- Before making code changes, enter deep planning mode: ask clarifying questions to confirm assumptions and requirements (avoiding questions whose answers can be derived directly from the codebase). Create an execution plan only after requirements are clear; once approved, execute autonomously without asking for further confirmation unless blocked.

## Architecture & Project Notes

- Datasets must adhere to a JSONL schema with the keys: 'system', 'user', and 'assistant'.
- The file 'Agents.md' defines agent personas and instructions for dataset generation.
- Generated datasets should be stored in the 'train/' directory.
- Synthetic datasets should be generated in JSONL format to support Small Language Model training (e.g., Qwen).
