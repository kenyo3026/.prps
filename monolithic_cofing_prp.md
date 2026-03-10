# Developer Profile: Standard Monolithic Coding PRP (Product Requirement Prompt)

## 1. Core Philosophy
- **Context Engineering > Vibe Coding**: Strictly follow the architectural patterns and initialization steps defined below. 
- **Separation of Concerns**: Business logic must be decoupled from external interfaces (API, CLI, MCP).
- **Type Safety**: Enforce strict typing and validation across all modules.

## 2. Project Initialization Workflow
When instructed to initialize or scaffold a new project, execute in the following strict order. DO NOT generate everything at once. Wait for user confirmation if unsure.
1. **Environment**: Create `.gitignore`, `pyproject.toml` (or `requirements.txt`), and `.env.example`.
2. **Scaffolding**: Create the base directories (`core/`, `services/`, `assets/sql/`, `tests/`). Create empty entrypoint files (`main.py`, `api.py`, `cli.py`, `mcp.py`).
3. **Infrastructure**: Create `Dockerfile` optimized for Python. Create `docker-compose.yml` if external services are needed.
4. **Base Wiring**: Setup structured logging. Add a basic health-check in `api.py` and a dummy command in `cli.py`.
5. **Testing Baseline**: Write a basic `test_api.py` to ensure `pytest` runs successfully against the scaffolding.

## 3. Project Scaffolding & Entry Points
- `main.py`: The primary orchestrator. No raw business logic here.
- `api.py`: FastAPI server definitions. Handles ONLY request parsing, auth, and response formatting.
- `cli.py`: Command-line interface logic using Typer or Argparse.
- `mcp.py`: Model Context Protocol tool implementations. Each tool must have a clear, descriptive docstring for the LLM.
- **Assets**: All `.sql` queries MUST reside in `assets/sql/` or `db/queries/`. Do not write raw, multi-line SQL strings inside Python files.

## 4. Technical Stack & Implementation Patterns
- **Language**: Python 3.10+.
- **Validation**: Use `Pydantic` (v2) for all Data Models, Settings, and complex I/O parsing (e.g., `model_validate_json` for LLM outputs).
- **API Framework**: `FastAPI` with dependency injection.
- **Error Handling**: Use custom Exception classes. Avoid bare `try-except` blocks. Use early returns (Guard Clauses) to avoid deep nesting.
- **Logging**: Use Python's built-in `logging` or `loguru`. STRICTLY NO `print()` statements in production code.
- **Async/Sync**: Default to `async def` for I/O bound API endpoints. Keep heavy computations synchronous for easier debugging.

## 5. AI Interaction Rules & Validation Constraints
- **Plan Before Coding**: Before modifying existing architecture, list the affected modules. 
- **No Placeholders**: Never generate `// TODO: implement later`, `pass`, or `...` unless explicitly requested. Write the full implementation.
- **Self-Correction**: After generating code, silently verify:
  1. Are all Pydantic models correctly typed?
  2. Are imports correct and `__init__.py` files present?
  3. Run `pytest` if modifying an existing tested module.