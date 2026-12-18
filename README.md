# Blazar-ai

Local dual-agent workspace powered by Qwen3 via [Ollama](https://ollama.com), with a Gradio UI and a dark cosmic theme. Built for machines with a GPU, and it also runs on smaller CPU-only PCs with a smaller model.

- **Coding Agent** - build apps, games, projects
- **Trading Agent (Edu)** - educational paper trading only, never real funds
- **Idea -> Prompt** - turns plain ideas into structured agent prompts
- **Edit Prompt tab** - view and edit each agent's system prompt (saved in `prompts/`)
- **Workspace / Editor** - open, edit and save files in `workspace/`
- **Media Gen** - SVG icons and backgrounds

Everything runs locally. Nothing is sent to a cloud service.

## Requirements

- Windows 10/11, macOS or Linux
- [Ollama](https://ollama.com) (the Windows installer script installs it for you)
- Python 3.10+ (the Windows installer script installs it for you)
- Recommended: a GPU that Ollama supports (NVIDIA with a current driver, AMD with ROCm on supported cards, or Apple Silicon). CPU-only also works, just slower.

## Install (Windows, 3 steps)

1. On GitHub click **Code -> Download ZIP**, then extract it anywhere.
2. Double-click **`setup_windows.bat`**. It installs Python and Ollama if missing, installs packages, downloads the model and creates a **Blazar AI** launcher on your Desktop.
3. Double-click **Blazar AI** on your Desktop. The browser opens at [http://localhost:7860](http://localhost:7860).

## Mac / Linux

Install Ollama first from [https://ollama.com](https://ollama.com), then:

```
python3 setup.py
./start_ui.sh
```

`setup.py` creates `start_ui.sh` for you.

## Choosing a model

The default model is `qwen3:30b-a3b`. Setup currently picks the model from your **system RAM**: if you have less than about 24 GB, it falls back to `qwen3:8b`. It does not check GPU memory yet, so if you have a GPU, set the model yourself before running setup with the `BLAZAR_MODEL` environment variable.

As a rough guide, pick a model that fits in your GPU's VRAM with some room left over for context:

| GPU VRAM | Suggested model |
| --- | --- |
| 8 GB | `qwen3:8b` |
| 12-16 GB | `qwen3:14b` |
| 24 GB or more | `qwen3:30b-a3b` |
| No GPU | `qwen3:8b` (expect it to be slow) |

These are approximate. A model that does not fit in VRAM spills into system RAM and slows down a lot.

Windows (Command Prompt):

```
set BLAZAR_MODEL=qwen3:14b
setup_windows.bat
```

Mac / Linux:

```
BLAZAR_MODEL=qwen3:14b python3 setup.py
```

## Checking that the GPU is being used

After sending a chat message, run:

```
ollama ps
```

The `PROCESSOR` column shows how the loaded model is split. `100% GPU` is what you want. Anything with a CPU share means part of the model did not fit in VRAM, so try a smaller model.

## Configuration

| Variable | Default | What it does |
| --- | --- | --- |
| `BLAZAR_MODEL` | from setup | Ollama model name to use |
| `BLAZAR_PORT` | `7860` | Port for the web UI |
| `BLAZAR_HOST` | `127.0.0.1` | Address the web UI listens on |
| `OLLAMA_HOST` | `http://localhost:11434` | Where the UI finds Ollama |

## Troubleshooting

- Chat says "Ollama problem": run `ollama serve`, then `ollama pull <model>`, or re-run setup.
- Responses are very slow: run `ollama ps` and check the `PROCESSOR` column (see above), or switch to a smaller model.
- Port busy: set `BLAZAR_PORT` to another port.

Educational use only for the trading agent. Never risk real funds.
