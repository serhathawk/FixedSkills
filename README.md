<div align="center">

<img src="./assets/banner.png" alt="FixedSkills — Zero-Conflict Skill Architecture for AI Coding Agents" width="100%" />

<br />

# FixedSkills

**The best open-source AI coding agent skills — fixed, harmonized, and wired into one zero-conflict global setup.**

[![Agents](https://img.shields.io/badge/Works_With-Claude_Code%20%7C%20Antigravity%20%7C%20Codex%20%7C%20Cursor%20%7C%20Gemini_CLI%20%7C%20Kimi%20%7C%2020%2B-22D3EE?style=flat-square)](#supported-agents)
[![OS](https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-8B5CF6?style=flat-square)](#quick-start)
[![Token Efficiency](https://img.shields.io/badge/Graphify_Auto--Sync-0_LLM_Tokens-10B981?style=flat-square)](#silent-graphify-auto-sync)
[![Setup](https://img.shields.io/badge/Install-1_Prompt_Setup-F59E0B?style=flat-square)](#quick-start)

[Why FixedSkills?](#why-fixedskills) • [Before vs. After](#see-the-difference-real-examples) • [How It Works](#how-it-works) • [What's Inside](#whats-inside) • [Auto-Sync](#silent-graphify-auto-sync) • [Supported Agents](#supported-agents) • [Quick Start](#quick-start)

</div>

> [!TIP]
> **One prompt. Zero clashes. Works globally across every existing and future project.**  
> Copy [`PROMPT.md`](./PROMPT.md) into a new chat in **Claude Code, Google Antigravity, OpenAI Codex, Cursor, Gemini CLI, Kimi Code, or OpenCode** — your agent auto-detects your OS and harness, installs & harmonizes the full stack, wires the silent background hook, and self-verifies.

---

## Why FixedSkills?

Installing **Superpowers**, **Caveman**, **Ponytail**, **Graphify**, and **REA** separately sounds great — until they start colliding:

- **Superpowers vs. Caveman clash:** Superpowers wants thorough architectural discovery and clear plans. Caveman forces `"Always Active"` terse fragments. Left unpatched, your agent either grunts half-baked plans or forces robotic A/B/C/D multiple-choice quizzes instead of talking like an engineer.
- **Graphify either goes stale or spams your chat:** Tell your agent to update the knowledge graph and it burns tokens announcing *"Graphify updated!"* at the end of every single message. Don't remind it, and your graph quietly rots for weeks.
- **Over-engineering & fragile multi-machine setup:** Agents love inventing abstractions nobody asked for, and wiring global rules, `Stop` hooks, cross-platform background workers, Ghidra, and JADX Headless MCP by hand takes hours and breaks across operating systems.

**FixedSkills eliminates every conflict and automates the entire setup in one prompt.**

---

## See the Difference (Real Examples)

### 1. Starting a New Project: *"Build me an article analyzer app"*

| Default Clashing Setup ❌ | FixedSkills ✅ |
| :--- | :--- |
| Immediately dumps a 5-question A/B/C/D exam (`Q1: Pick A/B/C...`) **or** blindly guesses React + SQLite + dark mode and generates 15 files you never asked for. | **Caveman mutes automatically.** Superpowers talks like a sharp senior colleague — asks natural, focused questions to fill every blank, agrees on architecture, writes a bite-sized plan, and only *then* executes faithfully with minimal Ponytail code. |

### 2. Small Maintenance Tweak: *"Move the wallet button left and remove the emoji"*

| Default Clashing Setup ❌ | FixedSkills ✅ |
| :--- | :--- |
| *"Sure! I'd be happy to help with that! First let me examine the template... I have updated the button alignment and removed the emoji... Also I ran `graphify update` and refreshed your graph!"* *(180 wasted tokens + extra tool turn)* | *"Moved wallet button left, stripped emoji in `templates/index.html:2071`. Skipped CSS refactor."* *(~20 tokens. Zero fluff. Graphify auto-syncs silently in the background only when thresholds are met.)* |

### 3. Asking for a Big New Feature Mid-Project: *"Add multi-exchange live trading support"*

| Default Clashing Setup ❌ | FixedSkills ✅ |
| :--- | :--- |
| Caveman stays stuck ON, replying with cryptic 4-word fragments while glossing over critical architectural trade-offs and edge cases. | **Caveman drops instantly.** Full natural language returns to weigh trade-offs, clarify every requirement, update the plan, execute, and seamlessly resume Caveman once done. |

---

## How It Works

FixedSkills guides your agent through a **5-phase dynamic lifecycle** — deep and articulate when decisions matter, razor-terse when shipping routine edits:

```mermaid
flowchart TD
    A["New Project / Broad Feature / Big Change"] --> B["Phase 1: Deep Socratic Discovery<br/>(Superpowers ON · Caveman OFF · Zero Quiz Format)"]
    B --> C["Phase 2: Mutual Alignment & Planning<br/>(writing-plans · Caveman OFF)"]
    C --> D["Phase 3: Faithful Execution<br/>(Ponytail Minimal Diff · TDD · Verify)"]
    D --> E["Phase 4: Routine Edits & Bug Fixes<br/>(Caveman ON · High-Density · Low Tokens)"]
    E -- "Small tweak / fix" --> E
    E -- "Big feature / New questions / Complex trade-offs" --> B
```

- **Phase 1 — Discovery (`Caveman OFF`):** Exhaustive, natural conversation to close every gap with zero blind assumptions and zero A/B/C/D quizzes.
- **Phase 2 — Planning (`Caveman OFF`):** Converts agreed decisions into a concrete, verifiable step-by-step plan before touching code.
- **Phase 3 — Execution (`Ponytail ON`):** Ships the smallest complete diff with reuse-first discipline, root-cause fixes, and verification.
- **Phase 4 — Routine Maintenance (`Caveman ON`):** Handles bounded edits, tweaks, and bug fixes immediately with terse, token-saving replies.
- **Phase 5 — Dynamic Re-Activation (`Caveman OFF`):** Any major new feature, clarifying question, or complex architectural trade-off immediately mutes Caveman and returns to Phase 1.

---

## What's Inside

Upstream tools stay clean — FixedSkills adds the orchestration layer, conflict patches, and zero-token automation across **8 harmonized components**:

### Core Coding Stack *(Installed by Default)*

| # | Component | Upstream Repo | What FixedSkills Fixes / Adds |
| :-: | :--- | :--- | :--- |
| **1** | **Superpowers** | [obra/superpowers](https://github.com/obra/superpowers) | Enforces natural Socratic discovery, **strictly bans A/B/C/D test quizzes**, eliminates blind assumptions, and locks in planning before coding. |
| **2** | **Caveman** | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Patches Caveman's `"Always Active"` rule into **dynamic auto-muting** during discovery, planning, questioning, and complex explanations. |
| **3** | **Ponytail** | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Keeps every diff surgical: YAGNI, standard library first, reuse existing helpers, root-cause bug fixes, and explicit skipped/risk notes. |
| **4** | **Graphify** | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Persistent AST codebase knowledge graph with mandatory architectural lookup (`graphify query`) and pre-flight fallback on large repos (`≥ 50` files / `≥ 10k` LOC). |
| **5** | **Silent Auto-Sync Hook** | Built-in (`PROMPT.md`) | Universal cross-platform `Stop` hook (`~/.fixedskills/graphify_auto_sync.py`) that auto-initializes and updates Graphify in the background with **0 LLM tokens and 0 chat spam**. |

### Optional Reverse Engineering Suite *(Asked During Setup)*

| # | Component | Upstream Repo | What FixedSkills Wires Up |
| :-: | :--- | :--- | :--- |
| **6** | **REA (Reverse Engineer Anything)** | [morluto/rea](https://github.com/morluto/rea) | Autonomous MCP server & skill for inspecting native binaries, Electron/JS bundles, firmware, and mobile apps without manual prompting. |
| **7** | **Ghidra** | [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) | Headless C/C++ native binary decompiler wired into REA's `GHIDRA_INSTALL_DIR` environment (with JDK 21). |
| **8** | **JADX + Headless MCP** | [skylot/jadx](https://github.com/skylot/jadx) · [jadx-headless-mcp](https://github.com/1013503897/jadx-headless-mcp) | Headless Android APK/DEX/AAB decompiler wired directly into REA's `REA_JADX_MCP_JAR` config. |

---

## Silent Graphify Auto-Sync

Instead of wasting LLM turns or spamming your chat, FixedSkills installs a tiny cross-platform Python script hooked into your agent's global `Stop` lifecycle event. It checks your workspace in **<100ms**, costs **0 LLM tokens**, and runs `graphify update .` in a detached, windowless background process **only when balanced thresholds are crossed**:

| Scenario | Trigger Threshold | Result |
| :--- | :--- | :--- |
| **New or existing ungraphed repo** | `≥ 50` code files **or** `≥ 10,000` LOC | Auto-builds initial graph + adds `graphify-out/` to `.gitignore` |
| **Structural change** | Any code file added or deleted | Silent background AST rebuild (after 2 min cooldown) |
| **Multi-file / sizable edit** | `≥ 3` modified code files **or** `≥ 2.5 KB` net delta | Silent background AST rebuild (0 chat spam) |
| **Slow single-file edits** | `≥ 1` dirty code file & `≥ 15 min` since last sync | Background catch-up sync so the graph never goes stale |
| **Small projects & tiny fixes** | `< 50` files or single-line typo tweaks | Skips in `<100ms` — zero CPU/disk churn |

> [!NOTE]
> Every graphed project keeps a quiet, auto-trimmed 50-line log at `graphify-out/.auto_sync.log` if you ever want to inspect when and why it last synced.

---

## Supported Agents

`PROMPT.md` automatically detects your active AI coding agent and operating system (`Windows / macOS / Linux`), mapping rules, hooks, and MCP configs to the exact native paths:

| Agent | Global Rules Path | Silent Graphify Hook | MCP / Optional RE Suite |
| :--- | :--- | :---: | :---: |
| **Claude Code** | `~/.claude/CLAUDE.md` | Native `Stop` hook (`settings.json`) | Supported |
| **Google Antigravity** | `~/.gemini/config/AGENTS.md` *(single-file, no `GEMINI.md` duplicate)* | Native `Stop` hook (`hooks.json`) | Supported *(single MCP registration)* |
| **OpenAI Codex (App & CLI)** | `~/.codex/AGENTS.md` | Native hook / git hook fallback | Supported |
| **Cursor** | `~/.cursor/rules/fixedskills.mdc` | Native `stop` hook (`hooks.json`) | Supported |
| **Gemini CLI** | `~/.gemini/GEMINI.md` | Native `AfterAgent` hook (`settings.json`) | Supported |
| **Kimi Code** | `~/.kimi/AGENTS.md` | Native `[[hooks]]` (`config.toml`) | Supported |
| **OpenCode / Copilot / Droid / Windsurf** | Native global `AGENTS.md` | Native hook / git hook fallback | Supported |

---

## Quick Start

Works out of the box on **Windows, macOS, and Linux** — no manual config editing needed.

1. Open **[`PROMPT.md`](./PROMPT.md)** and copy the entire bootstrap prompt.
2. Open a **new chat** in Claude Code, Antigravity, Codex, Cursor, Gemini CLI, Kimi Code, or OpenCode — paste it in and press **Enter**.
3. Answer **one quick question** *(which agent(s) to configure + whether you want the Core Coding Stack or Full Stack including the optional Reverse Engineering Suite)*.
4. Let your agent audit your existing plugins/skills/rules/MCP configs for conflicts or duplicates, install and harmonize the stack, patch Caveman, write the global rules, wire the silent hook, and run its built-in **end-to-end self-verification checklist**.
5. Start a fresh session (or restart your agent) — **FixedSkills is now permanently active across every existing and new project.**

---

## Repository Structure

```text
FixedSkills/
├── assets/
│   └── banner.png      # Hero banner
├── PROMPT.md           # Single copy-paste universal bootstrap prompt
└── README.md           # You are here
```

---

## Credits & Upstream Projects

FixedSkills stands on the shoulders of these awesome open-source projects — star them too:

- [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent
- [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) by Julius Brussee
- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) by Graphify Labs
- [morluto/rea](https://github.com/morluto/rea), [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra), [skylot/jadx](https://github.com/skylot/jadx), and [1013503897/jadx-headless-mcp](https://github.com/1013503897/jadx-headless-mcp)

---

<div align="center">
  Built & maintained by <a href="https://github.com/serhathawk">@serhathawk</a>
</div>
