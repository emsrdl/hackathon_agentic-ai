# 03-additional-examples – Map & How to Use It

This directory holds **extra examples** you can use as a reference during (or after) the hackathon. Nothing here is required for the main track, but almost everything here maps directly to concepts you’ll see in `01-hackathon/`.

## Quick Picks (If You’re In a Hurry)

If you only have limited time, try these first:

- `01-getting-started/01_declarative_pizza.py` – the original “hello world” style Flock example.
- `02-misc/01_persistent_pizza.py` – persistent blackboard basics (SQLite history).
- `03-engines/emoji_mood_engine.py` – deterministic engine instead of an LLM.
- `08-scheduling/01_simple_health_monitor.py` – minimal timer-scheduling example.

Then, come back and use the rest as a lookup library.

## Folder Map

- `01-getting-started/`  
  Core “classic” Flock examples: pizza, tools, tracing, joinspec, batchspec, etc. Great when you want a simpler version of a hackathon concept without the extra teaching scaffolding.

- `02-misc/`  
  Misc production-style features: persistent blackboard (SQLite), dashboard edge cases, scale tests (100+ agents), LM Studio integration, PRD generator, logging configuration.

- `03-engines/`  
  Custom engine examples: adapter comparison, JSONAdapter + MCP tools, and pure deterministic engines like `emoji_mood_engine` and `potion_batch_engine`.

- `04-agent-components/`  
  Per-agent components: `cheer_meter_component`, `plot_twist_component`, and patterns for adding metrics, quality gates, and custom behavior to individual agents.

- `05-orchestrator-components/`  
  Global components on the orchestrator: `kitchen_monitor_component`, `quest_tracker_component`, and patterns for system-wide monitoring, dashboards, and cross-agent coordination.

- `06-semantic/`  
  Semantic routing and context examples: intelligent ticket routing, multi-criteria semantic filtering, and a small verification script for semantic features.

- `07-server-components/`  
  HTTP server-component examples: authentication, CORS, health/metrics, artifacts & agents APIs, WebSockets, and a complete server composition example.

- `08-scheduling/`  
  Timer-based scheduling examples: periodic health checks, error log analyzers, daily reports, cron-like schedules, and more advanced scheduling patterns.

- `09-app-sketches/`  
  Larger “app-style” sketches: self-improving workflows, spec-driven development, and other experimental compositions. Use these for inspiration once you’re comfortable with the basics.

## How This Relates to the Hackathon Track

- If you want a **simpler version** of a hackathon concept, look for it here and then copy the pattern back into `01-hackathon/`.
- If you want **production-style patterns**, especially persistence, logging, and dashboards, browse `02-misc/` and `07-server-components/`.
- If you want to go deeper on **extensibility**, spend time in `03-engines/`, `04-agent-components/`, and `05-orchestrator-components/`.

All folders have their own `README.md` with details and exact `uv run ...` commands.
