# Nora

> Minimal Python Agent Runtime – Enterprise AI Agent focused on core productivity.  
> Clean, essential, pluggable via Skills. Supports OpenAI-compatible LLM, built-in tools, policy control, and WebUI streaming.

Nora is **not** a generic chatbot. It is a minimal execution kernel that prioritises:  
1️⃣ **Skills first** – if a relevant Skill exists, activate it.  
2️⃣ **Built‑in tools** – `read` / `write` / `bash`.  
3️⃣ **Explicit failure** – if a task cannot be completed, Nora says so, without pretending to solve it.

---

## Quick Start

### 1. Install dependencies

```bash
cd ../Nora
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure API key

```bash
cp .env.example .env
# Edit .env – set at least one provider key, e.g.:
# MOONSHOT_API_KEY=sk-...
```

### 3. Start Nora

```bash
# Interactive CLI
python main.py

# One‑shot CLI
python main.py "Hello, my name is Xiao Ming"

# WebUI
python main.py webui
# Open http://127.0.0.1:8000
```

---

## Adding the HTML‑PPT Skill (Professional HTML Presentations)

Nora can create **beautiful, professional HTML presentations** using the **html-ppt** skill. This skill provides a complete presentation studio with **36 themes**, **31 layouts**, **47 animations**, a true **presenter mode**, and full static HTML/CSS/JS output – no build step required.

The skill is originally from the open‑source project:  
👉 [https://github.com/lewislulu/html-ppt-skill](https://github.com/lewislulu/html-ppt-skill)

### What I did

- Built **Nora** – a free, open‑source AI agent that supports **pluggable Skills** (add or remove capabilities without touching the core runtime).  
- Adapted the **html-ppt skill** to Nora’s Skill interface.  
- **Modified parts of the skill’s code to improve its compatibility and reliability on Windows systems** (original scripts assumed Unix‑like environments).  
- Packaged it as a ready‑to‑use Skill that Nora can activate on demand.

### Prerequisite: Install Git Bash (Windows only)

The html-ppt skill uses shell scripts (e.g., `./scripts/new-deck.sh`, `./scripts/render.sh`).  
**On Windows, you must have Git Bash installed** to run these scripts.

- Download Git for Windows: [https://git-scm.com/downloads/win](https://git-scm.com/downloads/win)  
- During installation, select **“Git Bash Here”** and **“Use Git from the Windows Command Prompt”** (or “Use Git and optional Unix tools from the Command Prompt”).  
- After installation, you can open **Git Bash** from the Start Menu or right‑click a folder.

> ✅ **macOS / Linux** users do not need Git Bash – the standard terminal works fine.

### Step 1 – Install the html-ppt Skill

The skill is **already included** in Nora’s `skills/` directory. If you are starting from scratch or want the latest version:

```bash
# Clone the original repository (optional – the skill is bundled)
git clone https://github.com/lewislulu/html-ppt-skill.git
# Then copy the skill folder into Nora/skills/html-ppt/
```

**Or simply ensure the `skills/html-ppt/` folder exists** (it comes pre‑installed with Nora). The structure should look like:

```
Nora/skills/html-ppt/
├── SKILL.md              # Agent‑facing description and instructions
├── assets/               # themes, animations, runtime
├── templates/            # 15+ full decks, 31 single‑page layouts
├── scripts/              # helper scripts (new-deck.sh, render.sh)
└── references/           # detailed catalogs
```

### Step 2 – Run Nora

Start Nora as usual:

```bash
python main.py webui
```

Nora automatically discovers the `html-ppt` skill and makes it available to the LLM.

### Step 3 – Usage in Nora

In the WebUI or CLI, you can now ask Nora to create presentations:

**Example user requests:**

> “Create an 8‑slide tech sharing presentation with a cyberpunk theme.”  
> “Turn this outline into a pitch deck for investors.”  
> “Make a Xiaohongshu‑style image post, 9 slides, soft pastel theme.”  
> “Generate a presenter‑mode ready talk with speaker scripts on every slide.”

Nora will:

1. **Activate** the `html-ppt` skill.  
2. Generate the HTML presentation using the appropriate theme, layout, and animations.  
3. Save the output to `workspace/` (e.g., `workspace/my-presentation/`).  
4. Provide a **download link** so you can open the `.html` file in any browser.

### What you can do with the html-ppt skill

| Feature | Count | Notes |
|---------|-------|-------|
| **Themes** | 36 | Including cyberpunk, minimal white, xiaohongshu, glassmorphism, etc. |
| **Full‑deck templates** | 15 | Pitch deck, product launch, weekly report, course module, etc. |
| **Page layouts** | 31 | Cover, TOC, two‑column, timeline, mindmap, dashboard, etc. |
| **Animations** | 47 | 27 CSS (fade, rise‑in, glitch) + 20 Canvas FX (particle burst, knowledge graph, neural net) |
| **Presenter mode** | ✅ | Press `S` to open a dedicated presenter window with slide preview, speaker script, and timer. |

**Keyboard shortcuts (in any generated deck):**  
`← →` / `Space` – navigate  
`F` – fullscreen  
`S` – open presenter mode  
`N` – quick notes drawer  
`O` – slide overview grid  
`T` – cycle through themes  
`#` (or `?slide=N`) – deep link

### Windows‑specific improvements I made

The original html-ppt skill assumed a Unix shell. I modified:

- **Path separators** – changed hardcoded `/` to `os.path.join()` logic where the skill calls external scripts.  
- **Script invocation** – the skill now detects the OS and uses `bash` (via Git Bash) on Windows instead of assuming `/bin/bash`.  
- **File permissions** – scripts like `new-deck.sh` are called with `bash script.sh` rather than `./script.sh` to avoid permission errors.  
- **Line endings** – ensured all shell scripts are checked out with LF line endings (or converted automatically).

**As long as Git Bash is installed and available in your PATH**, the skill works seamlessly on Windows.

---

## Directory Structure (highlighting the html-ppt skill)

```
Nora/
├── core/             # Agent loop, LLM, Skill registry, ToolPolicy
├── tools_builtin/    # read, write, bash, activate_skill
├── skills/
│   ├── html-ppt/           # 👈 the presentation skill
│   │   ├── SKILL.md
│   │   ├── assets/
│   │   ├── templates/
│   │   ├── scripts/
│   │   └── references/
│   └── ... (other skills)
├── adapters/         # CLI & FastAPI WebUI
├── webui/            # Single‑file frontend
├── uploads/          # User uploaded files
├── workspace/        # Generated presentations go here
├── logs/             # Log files
├── config.yaml       # Configuration
└── main.py           # Entry point
```

---

## Core Design (unchanged)

### Execution priority

1. **Relevant Skill** → call `activate_skill`, then follow the skill’s instructions.  
2. **No relevant Skill** → use `read` / `write` / `bash` to complete the task.  
3. **Cannot complete** → state the limitation clearly, do not hallucinate a solution.

### ToolRegistry & ToolPolicy

- **Registry** manages OpenAI function schemas, executes handlers, and applies `ToolPolicy` (allow / confirm / block).  
- **Policy** is freedom‑first: only dangerous operations are blocked or require confirmation.  
- In the WebUI, confirmation requests pop up a button; once confirmed, the original tool call is executed without asking the model to regenerate it.

### Skills

Skills are **documentation‑driven**. Only `name` and `description` are loaded at startup. When the LLM calls `activate_skill`, the full `SKILL.md` is loaded. This keeps context lean and prevents guesswork.

---

## Built‑in Tools (reminder)

| Tool | Description |
|------|-------------|
| `read` | Read text files (max 10k chars) |
| `write` | Write text files – restricted to `workspace/` |
| `bash` | Execute shell commands – returns `exit_code/stdout/stderr`, controlled by `ToolPolicy` |
| `activate_skill` | Load full documentation of a skill on demand |

**Directory conventions:**  
- `uploads/` – user input area.  
- `workspace/` – default output for generated files (presentations, documents, etc.).  
- After writing to `workspace/`, Nora provides a download link: `/download/<relative_path>`.

---

## WebUI & API (unchanged)

- **Streaming SSE** – `assistant_delta`, `tool_result`, `confirmation_required`, `agent_done`, `agent_error`.  
- **Session history** – stored in memory (per service process). Each session keeps up to 20 messages; truncates when exceeding 80k characters.  
- **File download** – `GET /download/{path}` (restricted to `workspace/`).  
- **Confirmation** – `POST /api/tool/confirm` with `confirmation_id`.

---

## Switching LLM

Edit `config.yaml`:

```yaml
active_provider: qwen
```

Or use the WebUI dropdown. Providers without an API key are disabled.

---

## Current Boundaries

- Confirmations are in‑memory – lost if the service restarts.  
- `bash` is powerful – suitable for trusted local use. Add sandboxing before deploying publicly.  
- New capabilities should be added as **Skills**, not to the core runtime.  
- **Windows users must have Git Bash installed** to use the html-ppt skill’s helper scripts.

---

## Adding Your Own Skill

1. Create a directory under `skills/` (lowercase letters, numbers, hyphens).  
2. Add a `SKILL.md` with YAML frontmatter.  
3. Optionally place scripts in `scripts/`.  
4. Restart Nora.

Example `SKILL.md`:

```markdown
---
name: my-skill
description: When to use this skill – one sentence.
---

# My Skill

## How to use

Run the script:

    python skills/my-skill/scripts/run.py
```

The built‑in `html-ppt` and `markitdown` skills follow the same pattern.

---

**Enjoy using Nora – your minimal, skill‑ready AI agent.**  
Now you can create stunning HTML presentations, convert documents to Markdown, and extend functionality with any Skill you need.