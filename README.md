# 🦆 Flock Hackathon – Onboarding & Repo Guide

Welcome to the **Flock Hackathon** repository!  
This repo gives you a pre-configured playground for building and experimenting with Flock’s blackboard-style AI agents – no local setup required.

The only thing you need to do is open this repo on GitHub, create a Codespace, wait for the environment to finish bootstrapping, and then run a single sanity-check command.

---

## 🚀 1. One‑Click Onboarding with GitHub Codespaces

You do **not** need to install Python, UV, or set env vars locally. Everything is prepared in a dev container.

1. Open this repository on GitHub in your browser.
2. Click the green **“Code”** button → **“Create codespace on main”**.
3. Wait while the Codespace starts. It will automatically:
   - Build a container image based on `ghcr.io/astral-sh/uv:python3.12`  
   - Install Node.js 22 for dashboard-related examples  
   - Run `uv sync --frozen` to install all Python dependencies  
   - Inject the preconfigured **API keys and secrets** for the workshop
4. When the terminal prompt in the Codespace is ready and `uv sync` has finished, you’re good to go.
5. In the Codespace’s VS Code instance, open the command palette (**F1**) → **“Python: Select Interpreter”** and select the interpreter from the repo’s `.venv` folder (this ensures linting, running, and debugging all use the same environment as `uv`).

> If you’re normally a Windows user: inside the Codespace you’re in a **Linux** environment, so use `/` as the path separator in commands.

---

## ✅ 2. Sanity Check: Run Your First Agent

From the repository root inside your Codespace, run:

```bash
uv run 01-hackathon/01_basic_agent.py
```

You should see Flock spin up, create a simple agent, and print some output.  
If this works, your environment is correctly configured and you’re ready for the hackathon.

---

## 📁 3. Repository Structure

This repo is intentionally small and focused. There are **three main code folders** you’ll use during the hackathon:

### `01-hackathon/` – Main Hackathon Track

The primary learning path for the event. Start here.

- `01_basic_agent.py` – Your first agent and blackboard interaction  
- `02_multi_agent_chain.py` – Simple pipelines and data flow  
- `03_conditional_consumption.py` – `where=` filters and conditional logic  
- `04_fan_out_publishing.py` – Generating multiple outputs efficiently  
- `05_semantic_subscriptions.py` – AI-powered routing & semantic matching  
- `06_timer_scheduling.py` – Periodic & scheduled execution  
- `07_joinspec_correlation.py` – Correlating multiple artifact types  
- `08_custom_engines.py` – Deterministic/custom processing logic  
- `09_mcp_web_researcher.py` – Web MCP tools  
- `10_mcp_filesystem_roots.py` – Filesystem MCP and sandboxed roots  
- `11_agent_components_news_batching.py` – Components + batching + MCP

👉 See `01-hackathon/README.md` for detailed explanations and “Now it’s your turn” challenges for each step.

### `02-patterns/` – Focused Pattern Reference

Small, targeted examples that showcase **specific Flock patterns** you’ll likely want to use during the hackathon:

- `publish/` – Single publish, multi-publish, fan-out, multi fan-out, dynamic fan-out
- `visibility/` – Visibility controls and access patterns on the blackboard

These are ideal when you want to copy a pattern into your own hackathon solution and adapt it.

### `03-additional-examples/` – Deeper & Nerdier Examples

Extra material for when you want to go beyond the hackathon track or need inspiration:

- `01-getting-started/` – Original intro examples (pizza, tools, tracing, joinspec, batchspec, etc.)  
- `02-misc/` – Persistent blackboard history, dashboard edge cases, scale testing, local LLMs (LM Studio), logging patterns  
- `03-engines/` – Custom deterministic engines  
- `04-agent-components/` – Per-agent components and quality gates  
- `05-orchestrator-components/` – Global orchestrator components and monitoring  
- `06-semantic/`, `07-server-components/`, `08-scheduling/` – More advanced patterns around semantic routing, server components, and timer-based workflows  
- `09-app-sketches/` – Sketches and experiments for larger app-style compositions

Use these folders as **reference and inspiration**, not required reading.

---

## 🧠 4. Typical Workshop Flow

1. **Sanity check** – Run `uv run 01-hackathon/01_basic_agent.py`.  
2. **Follow the track** – Work through the files in `01-hackathon/` in order.  
3. **Use patterns** – When you need a publishing or visibility trick, look at `02-patterns/`.  
4. **Dig deeper (optional)** – Explore `03-additional-examples/` for advanced features, observability, or production-style patterns.  
5. **Build your own** – Start modifying the hackathon examples or create new scripts that use the same patterns.

Throughout, **AGENTS.md** in the repo root is your deep-dive guide to Flock’s architecture, error handling, scheduling, fan-out, context providers, and more.

---

## 🛠️ 5. Local Development (Optional)

The recommended path for the hackathon is **Codespaces**. If you prefer running locally anyway:

1. Install **Python 3.12+** and **UV**.
2. Copy `.env_template` to `.env` and fill in the required values (API keys, default model, etc.).  
3. Run:

   ```bash
   uv sync
   uv run 01-hackathon/01_basic_agent.py
   ```

If something behaves differently between local and Codespace runs, prefer the Codespace setup for the event.

---

## 🧭 6. Dashboard Quick Tips

- Most examples use a `USE_DASHBOARD` flag at the top of the file. Set it to `True` to start the web UI on `http://localhost:8344` inside your Codespace.  
- When dashboard mode is enabled, the script will usually keep running until you stop it (`Ctrl+C`) instead of exiting immediately.  
- If the page doesn’t load, check the terminal for a line like `Uvicorn running on http://0.0.0.0:8344` and wait for the initial build logs to finish.

---

## 🆘 7. Troubleshooting

- **Codespace seems stuck on setup**  
  - Wait until the `uv sync --frozen` step completes in the terminal.  
  - If it fails, try stopping and restarting the Codespace.

- **`uv run` fails with missing API key / credentials**  
  - In a Codespace, secrets should already be configured.  
  - Double-check with `echo $OPENAI_API_KEY`. If it’s empty, ask the workshop organizers.

- **Import errors for `flock` / `flock.core`**  
  - Make sure `uv sync` has finished successfully.  
  - Run `uv run python -c "from flock import Flock; print('✅ Ready!')"` to verify.

If you’re still stuck, contact the hackathon mentors or organizers and mention which command you ran and the full error output.

---

**Have fun hacking with Flock! 🚀**


---

## 🎯 What's Next?

After completing these examples, you'll be ready to:
- ✅ Build production multi-agent systems
- ✅ Integrate external tools via MCP
- ✅ Implement advanced logic operations (joins, batching)
- ✅ Add observability and security
- ✅ Extend with custom components and engines
- ✅ Scale to 100+ agents

**Ready to start? Pick your learning path above! 🚀**

---

*This is a showcase repository for [Flock](https://github.com/whiteducksoftware/flock) - a production-grade blackboard-first AI agent orchestration framework.*
