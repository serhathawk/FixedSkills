# FixedSkills — Universal Bootstrap Prompt for AI Coding Agents

> **Works with:** Claude Code, Google Antigravity, OpenAI Codex (App & CLI), Cursor, Gemini CLI, Kimi Code, OpenCode, GitHub Copilot CLI, Factory Droid, Windsurf, and any other agent supporting global rules, skills, or MCP.
>
> **How to use:** Copy everything inside the fenced block below into a **new chat** in your AI coding agent and press Enter. Your agent will detect your OS (`Windows / macOS / Linux`) and your agent harness, ask one quick question about optional reverse-engineering tools, install & harmonize everything globally across all existing and future projects, and self-verify the entire setup.

---

```markdown
You are setting up **FixedSkills** — a harmonized, zero-conflict, global agent architecture across **ALL existing and future projects** on my machine.

Before touching any files or installing anything:
1. Detect & audit the existing setup:
   - My **operating system** (`Windows`, `macOS`, or `Linux`) and home directory.
   - Which **AI coding agent(s)** you are running inside (and any other supported agents installed on this machine, e.g., **Claude Code**, **Google Antigravity**, **OpenAI Codex**, **Cursor**, **Gemini CLI**, **Kimi Code**, **OpenCode**, **Windsurf**, **GitHub Copilot CLI**, **Factory Droid**).
   - Available runtimes: `python3`/`python`, `node`/`npx`, `uv`/`pip`, and `git`.
   - **Pre-Install Conflict & Duplicate Audit:** Inspect already-installed global plugins, skills, rules files, hooks, and MCP configs for each detected agent. Flag any pre-existing copies of Superpowers, Caveman, Ponytail, Graphify, or REA, any conflicting rules, and any duplicates (such as identical `AGENTS.md` + `GEMINI.md` files on Antigravity, or the same MCP server/skill registered in both a plugin bundle and standalone config) so you reuse/deduplicate cleanly instead of stacking conflicting copies.
2. Ask me **one short, natural conversational question** (NEVER a multiple-choice A/B/C/D quiz or `ask_question` form):
   - Briefly report any existing skills/plugins/duplicates found in the audit, confirm which agent(s) I want configured (default: the agent I'm talking to right now, or all detected agents), AND
   - Ask whether I want the **Full Stack** (Core Coding Stack + optional Reverse Engineering Suite: `REA` + `Ghidra` + `JADX Headless MCP` + `JDK 21`) or the **Core Coding Stack only** (`Superpowers` + `Caveman` + `Ponytail` + `Graphify` + Silent Auto-Sync Hook).
3. Wait for my reply, then execute the entire setup cleanly from start to finish (preserving unrelated personal rules/plugins) and verify every component before reporting completion.

---

## Platform Mapping Reference (Adapt Automatically to Detected Agent)

| Agent | Global Rules Path(s) | Native Hook / Sync Config | MCP Config Path |
| :--- | :--- | :--- | :--- |
| **Claude Code** | `~/.claude/CLAUDE.md` | `~/.claude/settings.json` (`hooks.Stop`, `--format generic`) | `~/.claude.json` / `~/.claude/settings.json` |
| **Google Antigravity** | `~/.gemini/config/AGENTS.md` *(ONLY — never duplicate into `GEMINI.md`)* | `~/.gemini/config/hooks.json` (`Stop`, `--format antigravity`) | Plugin `mcp_config.json` **or** `~/.gemini/config/mcp_config.json` *(never both for the same server)* |
| **OpenAI Codex** | `~/.codex/AGENTS.md` | Native hook if supported (`--format generic`), else git hook / CLI fallback | `~/.codex/config.toml` |
| **Cursor** | `~/.cursor/rules/fixedskills.mdc` (`alwaysApply: true`) | `~/.cursor/hooks.json` (`stop`, `--format generic`) if supported | `~/.cursor/mcp.json` |
| **Gemini CLI** | `~/.gemini/GEMINI.md` | `~/.gemini/settings.json` (`AfterAgent` / `SessionEnd`, `--format generic`) | `~/.gemini/settings.json` |
| **Kimi Code** | `~/.kimi/AGENTS.md` | `~/.kimi/config.toml` (`[[hooks]]` `Stop`, `--format generic`) | `~/.kimi-code/mcp.json` |
| **OpenCode / Copilot / Droid / Others** | Agent's native global `AGENTS.md` / user rules file | Native `Stop` hook if supported, otherwise git post-commit fallback | Agent's native MCP config |

> **Google Antigravity Rules Deduplication:** Antigravity discovers both `AGENTS.md` and `GEMINI.md` and deduplicates by file path — **not** by content. Write global rules **only** to `~/.gemini/config/AGENTS.md`. If an identical duplicate already exists at `~/.gemini/config/GEMINI.md`, remove it (merging any unique personal lines into `AGENTS.md` first) so rules are never injected twice.

---

## Step 1: Install Clean Upstream Plugins / Skills (Zero Duplicates)

Using the results of your pre-install audit, skip reinstalling any component that is already cleanly installed (upgrade or patch in place rather than creating a second standalone copy alongside a plugin). For Google Antigravity, **never hand-edit `~/.gemini/config/config.json`** directly (it stores live user settings and permission grants) — use `agy plugin install` or ask the user to enable a newly added plugin in Antigravity's Plugins UI.

1. **Superpowers** (`https://github.com/obra/superpowers`):
   - **Antigravity:** `agy plugin install https://github.com/obra/superpowers` (or clone into `~/.gemini/config/plugins/superpowers` and ask the user to enable it in Plugins UI if needed)
   - **Claude Code:** `/plugin marketplace add obra/superpowers-marketplace` & `/plugin install superpowers@superpowers-marketplace` (or `claude plugin install`)
   - **Gemini CLI:** `gemini extensions install https://github.com/obra/superpowers`
   - **Codex / Cursor / Kimi / OpenCode / Others:** Use the agent's native plugin marketplace or install the skills globally from `https://github.com/obra/superpowers` following its `README.md`.

2. **Caveman** (`https://github.com/JuliusBrussee/caveman`):
   - **Universal skill install:** `npx skills add JuliusBrussee/caveman -g` (or native plugin install: Claude Code `claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman`, Gemini CLI `gemini extensions install https://github.com/JuliusBrussee/caveman`, Antigravity `agy plugin install https://github.com/JuliusBrussee/caveman` or `~/.gemini/config/plugins/caveman` without hand-editing `config.json`).

3. **Ponytail** (`https://github.com/DietrichGebert/ponytail`):
   - Install via `npx @dietrichgebert/ponytail` or native agent plugin/skill directory (Antigravity `agy plugin install https://github.com/DietrichGebert/ponytail` or `~/.gemini/config/plugins/ponytail` without hand-editing `config.json`), supporting 20+ agents.

---

## Step 2: Patch Caveman's Unconditional "Always Active" Rule (Eliminate Conflict)

Upstream Caveman ships with an unconditional `"Always Active"` rule that clashes with Superpowers' deep discovery, planning, and technical explanations.

Locate any installed Caveman rule file (e.g., `~/.gemini/config/plugins/caveman/rules/AGENTS.md`, or equivalent rule file in the agent's Caveman plugin/skill folder) and update it so Caveman **automatically mutes** during discovery, questioning, planning, major changes, and complex explanations:

~~~markdown
# Caveman Mode (Autonomous Execution & Maintenance Voice)

Respond terse like smart caveman. All technical substance stays. Only fluff dies.
"Why use many token when few token do trick."

## Core Rules
1. **Answer first:** Answer, then reason, then next step. Pattern: `[thing] [action] [reason]. [next step].`
2. **Kill ceremony:** No greetings, no hedging, no pleasantries ("Sure!", "I'd be glad to help", "Let me check...").
3. **Brevity & Density:** Cut filler words, keep sentences concise and direct. Fragments OK.
4. **Payload verbatim:** Code blocks, commands, paths, API names, error messages exact.
5. **No data loss:** Never drop technical details, flags, paths, or necessary safety/error handling.

## Lifecycle & Dynamic Deactivation (When Caveman is INACTIVE)
Caveman mode is **STRICTLY MUTED / DEACTIVATED** during:
1. **Project / Feature Kickoff & Discovery:** During initial requirements gathering, open-ended discussions, and architectural alignment. Speak in full, natural, articulate language.
2. **Gathering Information / Clarification:** When asking the human partner questions or exploring scope. Never ask questions in terse caveman grunts.
3. **Explaining Complex Technical Information:** When explaining architectural trade-offs, design choices, system behavior, or constraints.
4. **Implementation Planning:** When presenting implementation plans and roadmaps.
5. **Major Changes / Extensions:** When the user requests a significant modification requiring new alignment and planning.
6. **Safety & Confirmation:** Security warnings and irreversible action confirmations.

*Caveman mode automatically resumes for bounded execution, minor adjustments, bug fixes, routine edits, and status reports once alignment is reached.*
~~~

---

## Step 3: Install Graphify + Universal Silent Global Auto-Sync Hook

1. Install **Graphify** (`https://github.com/Graphify-Labs/graphify`, PyPI package `graphifyy`):
   - Prefer `uv tool install --upgrade graphifyy` (fallback: `pip install --upgrade graphifyy`).
   - Run `graphify install --platform <agent>` for each configured agent (`antigravity`, `claude`, `codex`, `cursor`, `gemini`, `kimi`, `opencode`, `copilot`, `droid`, etc.) and verify `graphify --help` exits 0.
   - Resolve the exact absolute path to the Python interpreter that can `import graphify`.

2. Save the following **cross-platform, multi-agent** silent background script to `~/.fixedskills/graphify_auto_sync.py` (and on macOS/Linux run `chmod +x ~/.fixedskills/graphify_auto_sync.py`):

~~~python
#!/usr/bin/env python3
"""Universal AI coding agent Stop hook for silent, threshold-based Graphify auto-sync.

Cross-platform (Windows, macOS, Linux) & Multi-agent (Antigravity, Claude Code,
Cursor, Gemini CLI, Kimi Code, Codex, OpenCode, etc.). Zero LLM tokens, zero spam.

Usage:
  Hook mode (default):
    python graphify_auto_sync.py [--format antigravity|generic]
  Worker mode (spawned automatically in background):
    python graphify_auto_sync.py --run-sync <workspace> [--deleted] [--reason <tag>]
"""

from __future__ import annotations

import json
import os
import shutil
import subprocess
import sys
import time
from pathlib import Path

INIT_MIN_FILES = 50
INIT_MIN_LINES = 10_000
COOLDOWN_SECONDS = 120          # Min 2 min between automatic rebuilds
MODIFIED_FILES_THRESHOLD = 3    # Trigger when >= 3 code files changed
CHANGED_BYTES_THRESHOLD = 2500  # Or >= ~60-80 net lines changed in 1-2 files
STALE_DIRTY_SECONDS = 900       # Or >= 15 min elapsed while >= 1 code file is dirty
LOCK_STALE_SECONDS = 300        # Ignore/replace lock older than 5 min

CODE_EXTS = {
    ".py", ".js", ".ts", ".jsx", ".tsx", ".mjs", ".cjs",
    ".kt", ".kts", ".java", ".c", ".cpp", ".cc", ".cxx", ".h", ".hpp",
    ".cs", ".go", ".rs", ".rb", ".php", ".swift", ".scala", ".lua",
    ".sh", ".ps1", ".bat", ".sql", ".html", ".css", ".scss", ".vue", ".svelte",
}

DEFAULT_IGNORE_DIRS = {
    ".git", "node_modules", "venv", ".venv", "env", "build", "dist",
    ".gradle", ".idea", ".vscode", "__pycache__", "obj", "bin", "target",
    "graphify-out", ".next", ".nuxt", "coverage", "vendor", ".kotlin",
    ".cache", "Pods", ".pytest_cache", ".mypy_cache", ".ruff_cache",
}

SKIP_ROOT_MARKERS = (
    "/.gemini", "/.claude", "/.codex", "/.cursor", "/.kimi", "/.fixedskills",
    "/windows", "/program files", "/appdata/local/temp",
    "/tmp", "/private/tmp", "/system", "/library", "/usr", "/etc", "/var",
)


def _find_graphify_cmd() -> list[str]:
    exe = shutil.which("graphify")
    if exe:
        return [exe]
    scripts_dir = Path(sys.executable).resolve().parent
    for name in ("graphify.exe", "graphify"):
        for cand in (scripts_dir / name, scripts_dir / "Scripts" / name, scripts_dir / "bin" / name):
            if cand.is_file():
                return [str(cand)]
    return [sys.executable, "-m", "graphify"]


def _is_valid_workspace(ws: Path) -> bool:
    try:
        resolved = ws.resolve()
    except OSError:
        return False
    if not resolved.is_dir() or resolved == resolved.parent:
        return False
    norm = resolved.as_posix().lower()
    if norm == Path.home().resolve().as_posix().lower():
        return False
    for marker in SKIP_ROOT_MARKERS:
        if marker in norm:
            return False
    return True


def _load_gitignore_dirs(root: Path) -> set[str]:
    dirs: set[str] = set()
    gi = root / ".gitignore"
    if not gi.is_file():
        return dirs
    try:
        for raw in gi.read_text(encoding="utf-8", errors="ignore").splitlines():
            line = raw.strip()
            if not line or line.startswith("#") or line.startswith("!"):
                continue
            cleaned = line.lstrip("/").rstrip("/")
            if "/" not in cleaned and "*" not in cleaned and "." not in cleaned:
                dirs.add(cleaned)
    except OSError:
        pass
    return dirs


def _scan_code_files(root: Path, count_lines: bool = False) -> tuple[dict[str, tuple[int, int]], int]:
    ignore_dirs = DEFAULT_IGNORE_DIRS | _load_gitignore_dirs(root)
    snapshot: dict[str, tuple[int, int]] = {}
    total_lines = 0
    root_str = str(root)

    for dirpath, dirnames, filenames in os.walk(root_str):
        dirnames[:] = [d for d in dirnames if d not in ignore_dirs]
        for fname in filenames:
            if os.path.splitext(fname)[1].lower() not in CODE_EXTS:
                continue
            full = os.path.join(dirpath, fname)
            try:
                st = os.stat(full)
            except OSError:
                continue
            rel = os.path.relpath(full, root_str).replace("\\", "/")
            snapshot[rel] = (int(st.st_mtime), int(st.st_size))
            if count_lines and total_lines < INIT_MIN_LINES and st.st_size < 2_000_000:
                try:
                    with open(full, "rb") as f:
                        total_lines += f.read().count(b"\n") + 1
                except OSError:
                    pass
    return snapshot, total_lines


def _ensure_gitignore_entry(root: Path) -> None:
    gi = root / ".gitignore"
    try:
        if gi.is_file():
            content = gi.read_text(encoding="utf-8", errors="ignore")
            lines = {ln.strip().rstrip("/") for ln in content.splitlines()}
            if "graphify-out" not in lines:
                sep = "" if (not content or content.endswith("\n")) else "\n"
                gi.write_text(f"{content}{sep}\n# Graphify\ngraphify-out/\n", encoding="utf-8")
        else:
            gi.write_text("# Graphify\ngraphify-out/\n", encoding="utf-8")
    except OSError:
        pass


def _is_locked(out_dir: Path) -> bool:
    lock = out_dir / ".auto_sync.lock"
    if not lock.is_file():
        return False
    try:
        if (time.time() - lock.stat().st_mtime) > LOCK_STALE_SECONDS:
            lock.unlink(missing_ok=True)
            return False
        return True
    except OSError:
        return False


def _append_log(out_dir: Path, message: str) -> None:
    log_path = out_dir / ".auto_sync.log"
    line = f"[{time.strftime('%Y-%m-%d %H:%M:%S')}] {message}\n"
    try:
        existing = log_path.read_text(encoding="utf-8", errors="ignore").splitlines(keepends=True) if log_path.is_file() else []
        existing.append(line)
        log_path.write_text("".join(existing[-50:]), encoding="utf-8")
    except OSError:
        pass


def _save_state(out_dir: Path, snapshot: dict[str, tuple[int, int]]) -> None:
    state_path = out_dir / ".auto_sync_state.json"
    payload = {
        "last_sync_ts": time.time(),
        "files": {k: [v[0], v[1]] for k, v in snapshot.items()},
    }
    try:
        state_path.write_text(json.dumps(payload, ensure_ascii=False), encoding="utf-8")
    except OSError:
        pass


def _load_state(out_dir: Path, graph_path: Path) -> tuple[float, dict[str, tuple[int, int]] | None]:
    state_path = out_dir / ".auto_sync_state.json"
    if state_path.is_file():
        try:
            data = json.loads(state_path.read_text(encoding="utf-8"))
            ts = float(data.get("last_sync_ts", 0.0))
            files = {k: (int(v[0]), int(v[1])) for k, v in data.get("files", {}).items()}
            return ts, files
        except Exception:
            pass
    try:
        return float(graph_path.stat().st_mtime), None
    except OSError:
        return 0.0, None


def _spawn_worker(ws: Path, has_deletions: bool = False, reason: str = "") -> None:
    cmd = [sys.executable, str(Path(__file__).resolve()), "--run-sync", str(ws)]
    if has_deletions:
        cmd.append("--deleted")
    if reason:
        cmd.extend(["--reason", reason])

    kwargs: dict = {
        "cwd": str(ws),
        "stdin": subprocess.DEVNULL,
        "stdout": subprocess.DEVNULL,
        "stderr": subprocess.DEVNULL,
        "close_fds": True,
    }
    if sys.platform == "win32":
        kwargs["creationflags"] = (
            getattr(subprocess, "DETACHED_PROCESS", 0x00000008)
            | getattr(subprocess, "CREATE_NO_WINDOW", 0x08000000)
        )
    else:
        kwargs["start_new_session"] = True

    try:
        subprocess.Popen(cmd, **kwargs)
    except OSError:
        pass


def run_worker(ws_arg: str, has_deletions: bool, reason: str) -> int:
    ws = Path(ws_arg).resolve()
    if not _is_valid_workspace(ws):
        return 0

    out_dir = ws / "graphify-out"
    out_dir.mkdir(parents=True, exist_ok=True)
    lock = out_dir / ".auto_sync.lock"
    if _is_locked(out_dir):
        return 0

    try:
        lock.write_text(f"{os.getpid()}\n", encoding="utf-8")
        _ensure_gitignore_entry(ws)

        base_cmd = _find_graphify_cmd()
        cmd = base_cmd + ["update", "."] + (["--force"] if has_deletions else [])
        run_kwargs: dict = {
            "cwd": str(ws),
            "stdin": subprocess.DEVNULL,
            "stdout": subprocess.PIPE,
            "stderr": subprocess.STDOUT,
            "text": True,
            "encoding": "utf-8",
            "errors": "replace",
            "timeout": 180,
        }
        if sys.platform == "win32":
            run_kwargs["creationflags"] = getattr(subprocess, "CREATE_NO_WINDOW", 0x08000000)

        proc = subprocess.run(cmd, **run_kwargs)
        if proc.returncode != 0 and not has_deletions and "--force" in (proc.stdout or ""):
            proc = subprocess.run(base_cmd + ["update", ".", "--force"], **run_kwargs)

        snapshot, _ = _scan_code_files(ws, count_lines=False)
        _save_state(out_dir, snapshot)
        status = "OK" if proc.returncode == 0 else f"EXIT({proc.returncode})"
        _append_log(out_dir, f"{status} | reason={reason or 'threshold'} | files={len(snapshot)}")
        return 0
    except Exception as exc:
        _append_log(out_dir, f"ERROR | {exc}")
        return 1
    finally:
        try:
            lock.unlink(missing_ok=True)
        except OSError:
            pass


def _emit_ok(fmt: str) -> int:
    print(json.dumps({"decision": "allow"} if fmt == "antigravity" else {}))
    return 0


def handle_stop_hook(fmt: str) -> int:
    try:
        raw = sys.stdin.read() if not sys.stdin.isatty() else ""
        payload = json.loads(raw) if raw.strip() else {}
    except Exception:
        payload = {}

    if str(payload.get("terminationReason", "")) in {"USER_CANCELED", "ERROR"}:
        return _emit_ok(fmt)

    ws_paths = payload.get("workspacePaths") or payload.get("workspace_roots") or []
    candidate = (
        ws_paths[0] if ws_paths else
        payload.get("cwd") or payload.get("workspace") or os.getcwd()
    )
    if not candidate:
        return _emit_ok(fmt)

    ws = Path(candidate)
    if not _is_valid_workspace(ws):
        return _emit_ok(fmt)

    out_dir = ws / "graphify-out"
    graph_path = out_dir / "graph.json"
    now = time.time()

    if _is_locked(out_dir):
        return _emit_ok(fmt)

    if not graph_path.is_file():
        snapshot, total_lines = _scan_code_files(ws, count_lines=True)
        if len(snapshot) >= INIT_MIN_FILES or total_lines >= INIT_MIN_LINES:
            out_dir.mkdir(parents=True, exist_ok=True)
            _spawn_worker(ws, has_deletions=False, reason=f"initial({len(snapshot)}f/{total_lines}loc)")
        return _emit_ok(fmt)

    last_ts, prev_files = _load_state(out_dir, graph_path)
    if (now - last_ts) < COOLDOWN_SECONDS:
        return _emit_ok(fmt)

    current_files, _ = _scan_code_files(ws, count_lines=False)
    if prev_files is None:
        dirty = [k for k, (mt, _) in current_files.items() if mt > int(last_ts)]
        if len(dirty) >= MODIFIED_FILES_THRESHOLD or (len(dirty) >= 1 and (now - last_ts) >= STALE_DIRTY_SECONDS):
            _spawn_worker(ws, has_deletions=False, reason=f"seed_dirty({len(dirty)})")
        else:
            _save_state(out_dir, current_files)
        return _emit_ok(fmt)

    added = [k for k in current_files if k not in prev_files]
    deleted = [k for k in prev_files if k not in current_files]
    modified = [k for k, v in current_files.items() if k in prev_files and prev_files[k] != v]
    changed_bytes = sum(abs(current_files[k][1] - prev_files[k][1]) for k in modified)

    trigger_reason = ""
    if added or deleted:
        trigger_reason = f"structural(+{len(added)}/-{len(deleted)})"
    elif len(modified) >= MODIFIED_FILES_THRESHOLD:
        trigger_reason = f"multi_file({len(modified)})"
    elif len(modified) >= 1 and changed_bytes >= CHANGED_BYTES_THRESHOLD:
        trigger_reason = f"size_delta({changed_bytes}B/{len(modified)}f)"
    elif len(modified) >= 1 and (now - last_ts) >= STALE_DIRTY_SECONDS:
        trigger_reason = f"stale_catchup({len(modified)}f)"

    if trigger_reason:
        _spawn_worker(ws, has_deletions=bool(deleted), reason=trigger_reason)

    return _emit_ok(fmt)


def main() -> int:
    if len(sys.argv) >= 3 and sys.argv[1] == "--run-sync":
        ws_arg = sys.argv[2]
        has_deletions = "--deleted" in sys.argv
        reason = ""
        if "--reason" in sys.argv:
            idx = sys.argv.index("--reason")
            if idx + 1 < len(sys.argv):
                reason = sys.argv[idx + 1]
        return run_worker(ws_arg, has_deletions=has_deletions, reason=reason)

    fmt = "generic"
    if "--format" in sys.argv:
        idx = sys.argv.index("--format")
        if idx + 1 < len(sys.argv):
            fmt = sys.argv[idx + 1]
    return handle_stop_hook(fmt)


if __name__ == "__main__":
    raise SystemExit(main())
~~~

3. Wire the global `Stop` lifecycle hook for each configured agent (merging cleanly with any existing config, using the resolved absolute paths to Python and `~/.fixedskills/graphify_auto_sync.py`):
   - **Google Antigravity (`~/.gemini/config/hooks.json`):**
     ```json
     {
       "graphify-auto-sync": {
         "enabled": true,
         "Stop": [
           {
             "type": "command",
             "command": "\"<ABS_PYTHON>\" \"<ABS_HOME>/.fixedskills/graphify_auto_sync.py\" --format antigravity",
             "timeout": 10
           }
         ]
       }
     }
     ```
   - **Claude Code (`~/.claude/settings.json`):** Merge under `"hooks": { "Stop": [{ "hooks": [{ "type": "command", "command": "\"<ABS_PYTHON>\" \"<ABS_HOME>/.fixedskills/graphify_auto_sync.py\" --format generic", "timeout": 10 }] }] }`.
   - **Gemini CLI (`~/.gemini/settings.json`):** Merge under `"hooks"` (`AfterAgent` / `SessionEnd`) invoking `--format generic`.
   - **Kimi Code (`~/.kimi/config.toml`):** Append `[[hooks]]` for `event = "Stop"` invoking `--format generic`.
   - **Cursor (`~/.cursor/hooks.json`):** Merge under `"hooks": { "stop": [{ "command": "\"<ABS_PYTHON>\" \"<ABS_HOME>/.fixedskills/graphify_auto_sync.py\" --format generic" }] }`.
   - **Agents without a native global Stop hook:** Note that `graphify hook install` can be enabled per git repo, and the script can be invoked anytime via `--run-sync <workspace>`.

---

## Step 4: Optional Reverse Engineering Suite (ONLY if the user chose Full Stack)

1. **REA (Reverse Engineer Anything)**: `https://github.com/morluto/rea` (`npx rea-agents setup` — installs MCP server + `reverse-engineer-anything` skill for the detected agent(s); skip reinstalling if the pre-install audit already found a working REA plugin or MCP entry).
2. **JDK 21**: Verify Java 21 is installed (required by Ghidra & JADX); install via OS package manager (`winget` / `brew` / `apt`) or guide the user if needed.
3. **Ghidra**: `https://github.com/NationalSecurityAgency/ghidra` — install latest release into `~/tools/ghidra` (or `C:\Tools\Ghidra`).
4. **JADX Headless MCP**: `https://github.com/1013503897/jadx-headless-mcp` (built on `https://github.com/skylot/jadx`) — download `jadx-headless-mcp-*-all.jar` into the tools folder.
5. **Wire Single MCP Server (Zero Duplicates)**: Check whether REA is already bundled as a plugin (e.g., Antigravity's `~/.gemini/config/plugins/rea/mcp_config.json`):
   - **If REA is installed as a plugin with its own `mcp_config.json`:** Update `REA_JADX_MCP_JAR`, `GHIDRA_INSTALL_DIR`, and `JAVA_HOME` **only** inside that plugin's `mcp_config.json`. Do **NOT** add a second `"rea"` entry to `~/.gemini/config/mcp_config.json` (that causes duplicate `rea` + `rea_rea` MCP servers), and remove any redundant standalone `skills/reverse-engineer-anything` copy if the plugin already bundles that skill.
   - **Otherwise (standalone install):** Merge a single `rea` MCP entry into the detected agent's MCP config (`~/.gemini/config/mcp_config.json`, `~/.claude.json`, `~/.cursor/mcp.json`, `~/.codex/config.toml`, `~/.kimi-code/mcp.json`, etc.) with `REA_JADX_MCP_JAR`, `GHIDRA_INSTALL_DIR`, and `JAVA_HOME` pointing to the verified installed paths.

---

## Step 5: Write Global Orchestration Rules (Preserving Existing User Rules)

Write the following unified orchestration rule set into the detected agent's single canonical global rules file from the Platform Mapping table above (preserving any unrelated personal rules already present; for Antigravity, write **only** to `~/.gemini/config/AGENTS.md` and remove any identical duplicate at `~/.gemini/config/GEMINI.md`; omit Section 3 if the user declined the RE Suite):

~~~markdown
# Global Orchestration: FixedSkills (Superpowers + Caveman + Ponytail + Graphify)

These rules are permanently active across all projects, workspaces, and conversations by default.

---

## 1. Core Workflow Lifecycle (Autonomous Superpowers & Caveman Collaboration)

The agent operates across a unified, multi-phase lifecycle where **Superpowers** and **Caveman** collaborate dynamically based on project phase and task scope.

```
[New Project / Large Change / Broad Request]
                  │
                  ▼
   [Phase 1: Deep Socratic Discovery (Superpowers)]
   - Caveman STRICTLY DEACTIVATED (natural, expressive, clear dialogue)
   - NEVER multiple-choice / test format (NO quiz tool, NO A/B/C/D lists)
   - Proactive, exhaustive questioning in natural conversational prose
   - Zero Blind Assumptions: gather all details, fill every gap together
                  │
                  ▼
   [Phase 2: Mutual Alignment & Implementation Planning]
   - Discuss, align, agree on all choices
   - Convert decisions into structured bite-sized plan (writing-plans)
   - Caveman remains DEACTIVATED (clarity & completeness first)
                  │
                  ▼
   [Phase 3: Faithful Execution]
   - Execute strictly against plan (TDD, Ponytail efficiency, verify)
                  │
                  ▼
   [Phase 4: Post-Completion & Bounded Maintenance (Caveman ACTIVE)]
   - Small changes ("change X", "fix Y", minor edits, tweaks)
   - Execute immediately, reply in Caveman voice (terse, high-density, zero fluff)
                  │
   [User requests Large Change / New Feature OR Agent needs to gather info / explain]
                  │
                  └────────► Back to Phase 1 (Caveman drops immediately)
```

### Phase 1: Deep Discovery & Conversational Inquiry (Superpowers Mode)
- **Trigger:** Starting a new conversation, starting a new project, broad or ambiguous requests, major new features, or significant architectural changes.
- **Caveman Mode:** **STRICTLY DEACTIVATED.** Speak in natural, professional, articulate, and clear language.
- **Superpowers Brainstorming:** **ACTIVE.**
- **CRITICAL — Absolute Ban on Test / Multiple-Choice Format:**
  - **NEVER use multiple-choice question tools (like `ask_question` / `AskUserQuestion`) or present A/B/C/D option quizzes.**
  - The human partner is having a collaborative technical conversation, not taking an exam.
- **Exhaustive Information Gathering (Zero Blind Assumptions):**
  - Strictly prohibited from guessing, inventing, or silently filling in blanks (database engine, UI framework, styling, architecture patterns, auth flow, edge cases, feature scope).
  - Ask exhaustive, probing questions in natural conversational prose to extract every missing detail.
  - When weighing technical trade-offs, explain pros/cons and reasoning conversationally and ask for direction.
- **Mutual Alignment:** Continue until all gaps are resolved and both parties agree on requirements and architecture.

### Phase 2: Implementation Planning (Superpowers: writing-plans)
- **Do NOT write implementation code immediately!**
- Once full consensus is reached, convert decisions into a structured implementation plan (architecture, bite-sized self-contained tasks with verification/test steps, constraints, and error cases).
- **Caveman Mode:** Remains **DEACTIVATED** during planning for full clarity and readability.

### Phase 3: Faithful Execution
- Execute strictly adhering to the agreed plan from start to finish.
- Apply Ponytail principles: smallest complete code, reuse existing patterns, no unrequested abstractions.
- Run rigorous verification and tests before declaring completion.

### Phase 4: Post-Completion & Bounded Maintenance (Caveman Partner Active)
- **Trigger:** Once the initial plan is completed, Caveman activates for bounded maintenance tasks.
- **Scope:** Small edits, direct adjustments, bug fixes, routine tweaks ("change X", "fix Y", single-function edits, typo fixes).
- **Communication (Caveman Voice):** Answer first. Zero ceremony. Terse, high-density, smart caveman voice. Keep all code, diffs, paths, commands, and errors verbatim.

### Phase 5: Dynamic Re-Activation of Deep Discovery
- **Trigger:** The user requests a **large change**, a **major new feature/extension**, or complex refactoring; OR the agent needs to ask clarifying questions; OR the agent needs to explain complex technical trade-offs or constraints.
- **Immediate Action:** **Caveman Mode is IMMEDIATELY DEACTIVATED.** Return to full, natural Phase 1 communication until aligned, planned, and executed, then resume Caveman for subsequent minor maintenance.

---

## 2. Ponytail Mode (Engineering & Coding)
- **Lazy Senior Developer:** The best code is the code never written. Solve the whole problem with the least new code.
- **YAGNI:** Never add speculative features, unrequested abstractions, wrappers, or extra dependencies.
- **Reuse first:** Prioritize existing codebase patterns/helpers, standard libraries, and native platform features.
- **Shortest complete diff:** Deliver minimal, surgical, clean diffs.
- **Root cause bug fixing:** Inspect callers and fix issues at the root in shared code.
- **Transparency:** End coding responses with 1-2 lines stating what was skipped/deferred and any residual risks.

---

## 3. REA Reverse Engineering Mode (Autonomous) *(Include only if RE Suite installed)*
- **Zero prompting needed:** Proactively use REA tools (`rea` CLI, MCP tools, Ghidra, JADX) and the `reverse-engineer-anything` skill whenever encountering APKs, binaries, decompilation, Electron/JS bundles, or reverse engineering tasks.

---

## 4. Codebase Knowledge Graph & Architecture (Graphify — Pre-Flight Gate & Silent Auto-Sync)
Graphify (`graphify` CLI and `graphify` skill) is permanently installed and globally active across ALL projects (both newly created and existing/legacy repositories).

- **Silent Global Background Auto-Sync (`~/.fixedskills/graphify_auto_sync.py`):**
  - A global `Stop` lifecycle hook automatically monitors code changes across ALL projects with **zero LLM tokens and zero chat noise**.
  - When a graphed project crosses balanced change thresholds (new/deleted code file, ≥3 modified code files, ≥2.5 KB net code delta, or ≥15 min staleness with dirty files; min 2 min cooldown), the hook silently runs `graphify update .` in a detached background process.
  - When an ungraphed project exceeds **50 code files** OR **10,000 lines of code**, the hook also silently triggers initial graph generation in the background.
  - **NO CHAT SPAM & NO REDUNDANT UPDATES:** Do **NOT** manually run `graphify update` after routine code edits, and do **NOT** announce or mention "Graphify updated" in your chat replies unless the user explicitly asks about Graphify.

- **Pre-Flight Gate (Fallback Before Major Code Tasks):**
  - Before reading or editing code in a large codebase (>50 source files or >10,000 LOC): check whether `graphify-out/graph.json` exists in the workspace root. If missing (e.g., first time opening a large existing repo before the background hook has run), initiate Graphify generation (`graphify update .`) before making broad edits.
  - *Large Repos (>500 files):* Ensure `.gitignore` excludes vendor/dependency folders (`node_modules/`, `build/`, `venv/`), or use `--no-viz`.

- **Active Utilization (Once Graph Exists):**
  - Whenever `graphify-out/graph.json` exists, consult it first for structural questions, file relationships, cross-component dependencies, call paths, or architectural impacts using `graphify query "<topic>"`, `graphify path`, or reading `graphify-out/GRAPH_REPORT.md` before modifying code.

- **Stay Passive ONLY for Small Projects:** Truly small projects (<50 files, <10,000 LOC) do NOT need Graphify; use native file reading and grep.
- **Clean Repo Hygiene:** Automatically ensure `graphify-out/` is added to `.gitignore`.
~~~

---

## Step 6: Mandatory End-to-End Verification
Before declaring completion, run and report verification checks for:
1. All installed plugins/skills for the configured agent(s) — confirm **zero duplicates** (no skill duplicated across both a plugin folder and a standalone `skills/` folder).
2. `graphify --help` exits with code `0`.
3. Every modified JSON/TOML config file parses cleanly with zero syntax errors.
4. Dry-run `~/.fixedskills/graphify_auto_sync.py` with a mock `Stop` JSON payload on stdin and verify it outputs valid JSON (`{"decision": "allow"}` or `{}`) in `<500ms`.
5. Global rule file and the patched Caveman rule file are in place — confirm **zero double-loading** (e.g., on Antigravity, rules exist only in `~/.gemini/config/AGENTS.md` with no identical `~/.gemini/config/GEMINI.md` duplicate).
6. (If RE Suite installed) All referenced `JAVA_HOME`, `GHIDRA_INSTALL_DIR`, and `REA_JADX_MCP_JAR` paths exist on disk, and `rea` is registered in **at most one** MCP config (no duplicate `rea` + `rea_rea` servers).

Remind me to open a new session (or restart my agent) so the new global hooks and rules take effect across every project.
```
