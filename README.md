# Worldbuilding Studio

This repository is a focused public export of the Worldbuilding Studio work from the larger `inner_space` codebase.

It contains the parts needed to understand, run, and extend the Worldbuilding Studio system:

- core implementation in `src/conversation_os/`
- CLI entrypoint in `tools/conversation_os.py`
- HTTP and MCP surfaces for Worldbuilding Studio
- the Inner World miniapp under `product/inner_world_v1/miniapp/`
- guides under `docs/guides/`
- regression coverage, including `tests/test_worldbuilding_studio.py`

It intentionally excludes heavy local runtime state and generated artifacts such as:

- world data stores
- experiment outputs
- backups
- local runs
- release bundles

## Main files

- `src/conversation_os/worldbuilding_studio.py`
- `src/conversation_os/worldbuilding_studio_mcp.py`
- `src/conversation_os/cli.py`
- `src/conversation_os/miniapp.py`
- `tools/run_semantic_credit_sweep.py`
- `tools/run_three_state_showcase.py`

## Quick start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
python3 tools/conversation_os.py world-studio guide
```

## Test

```bash
pytest tests/test_worldbuilding_studio.py
```

## Notes

This export keeps some broader Conversation OS support code because Worldbuilding Studio depends on shared runtime modules inside `src/conversation_os/`.
