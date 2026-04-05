# system-doctor

A collection of Claude Code skills for diagnosing and fixing PC/Mac performance issues — covers system cleanup, hardware diagnostics, battery health, RAM analysis, and more.

## What are Claude Skills?

Skills are markdown files that give Claude a set of instructions to follow when triggered by specific keywords or commands. Think of them as custom slash commands with built-in logic, scripts, and step-by-step workflows.

Each skill lives in its own folder and is triggered by typing `/skill-name` in Claude Code.

---

## Skills

### [`/tune`](./tune/SKILL.md) — PC & Mac Performance Optimizer

Cross-platform system cleanup, optimization, and hardware diagnostics.

**Triggers:** `/tune`, `/tune quick`, `/tune deep`, `/tune dry`, `/tune battery`, `/tune hardware`, `/tune cache`, `/tune startup`

**What it does:**
- Kills background bloat processes (gaming launchers, unused apps)
- Disables unnecessary startup programs and services
- Clears browser caches (Chrome, Edge, Firefox, Safari)
- Cleans temp files, system logs, dev tool caches (npm, pip, yarn, brew)
- Prunes Docker containers and dangling images
- Sets power plan to High Performance
- Disables Windows animations / macOS visual effects
- Flushes DNS cache
- Scans for large files eating disk space

**Hardware diagnostics:**
- RAM: current vs max supported, upgrade options with cost estimates
- Battery: health %, cycle count, degradation history, plain-English verdict, replacement model + cost
- Disk: SMART health, space usage, warnings
- GPU: driver version and date

**Platforms:** Windows 10/11 · macOS Intel · macOS Apple Silicon (M1/M2/M3/M4)

---

## How to Install

1. Copy a skill folder (e.g. `tune/`) into your Claude skills directory:
   - **Windows:** `C:\Users\<you>\AppData\Roaming\Claude\skills\`
     or `C:\Users\<you>\.claude\skills\`
   - **macOS:** `~/.claude/skills/`

2. Restart Claude Code (or open a new session)

3. Type `/tune` (or whichever skill) to invoke it

---

## Structure

```
claude-skills/
└── tune/
    └── SKILL.md       ← skill instructions + embedded scripts
```

Each skill follows this format:
```markdown
---
name: skill-name
description: When and why to use this skill
---

# Instructions for Claude...
```

---

## Contributing

Feel free to fork and add your own skills. PRs welcome.

---

## License

MIT
