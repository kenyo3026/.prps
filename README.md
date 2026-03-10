# .prps

This repository contains the **Personalized Rules and Preferences (PRP)** for standardizing AI-assisted development (e.g., Cursor, Windsurf, Claude Code). 

The goal is to enforce a consistent, modular architecture—specifically separating logic into `main.py`, `api.py`, `mcp.py`, and `cli.py`—while preventing AI hallucination during project scaffolding.

## 📌 Core Configuration

All global engineering standards, architectural boundaries, and AI interaction rules are defined in a single monolithic file:

👉 **[`monolithic_coding_prp.md`](./monolithic_coding_prp.md)**

## 🚀 How to Use This PRP

To apply these rules to your AI IDE or Agentic Workflow, choose one of the following methods:

**Method 1: IDE Native (Recommended)**
Copy the contents of `monolithic_coding_prp.md` into your project's root directory and rename it to:
- `.cursorrules` (for Cursor)
- `.windsurfrules` (for Windsurf)

**Method 2: Agent Prompting**
When starting a new chat or task with an AI Agent, explicitly point to the file:
> *"Before we start, please read `monolithic_coding_prp.md` and strictly follow the Initialization Workflow and Architectural constraints defined inside."*

## 🏗️ Key Enforcements
By applying this PRP, the AI is constrained to:
1. **Deterministic Scaffolding:** Always create `.env.example`, Dockerfiles, and directory structures before writing logic.
2. **Strict Routing:** FastAPI endpoints stay in `api.py`, Model Context Protocol tools in `mcp.py`, and orchestration in `main.py`.
3. **Data Integrity:** Strict typing with Pydantic v2 and isolation of `.sql` assets.
4. **Self-Correction:** AI must implicitly verify imports, typings, and placeholders before completing a generation.