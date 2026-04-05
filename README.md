# system-doctor

A collection of Claude Code skills for diagnosing and fixing PC/Mac performance issues — covers system cleanup, hardware diagnostics, battery health, RAM analysis, and more.

## How it works

Each skill is a markdown file that gives Claude a set of instructions to follow when triggered by specific keywords or commands. Think of them as custom slash commands with built-in logic, scripts, and step-by-step workflows.

Each skill lives in its own folder and is invoked by typing `/skill-name` in Claude Code.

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

### [`/driver-report`](./driver-report/SKILL.md) — Full Driver Health Report

Comprehensive driver diagnosis in one pass — GPU, problem devices, outdated drivers, update advice. Report saved to Desktop.

**Triggers:** `/driver-report`, `check all my drivers`, `driver health`, `driver diagnosis`

---

### [`/driver-audit`](./driver-audit/SKILL.md) — Driver Audit

List all installed drivers with version, date, and manufacturer. Flags anything older than 1 year.

**Triggers:** `/driver-audit`, `show my drivers`, `list drivers`, `check driver versions`

---

### [`/driver-issues`](./driver-issues/SKILL.md) — Driver Issue Scanner

Scan Device Manager for broken, missing, or conflicting drivers with error code explanations and fix instructions.

**Triggers:** `/driver-issues`, `driver problem`, `device not working`, `yellow exclamation`, `driver error`

---

### [`/driver-update`](./driver-update/SKILL.md) — Driver Update Checker

Check which drivers have updates available. Detects GPU brand and gives direct download instructions.

**Triggers:** `/driver-update`, `update drivers`, `check for driver updates`, `drivers out of date`

---

### [`/driver-gpu`](./driver-gpu/SKILL.md) — GPU Driver Checker

Dedicated GPU driver check — detects NVIDIA/AMD/Intel, shows driver age, gives brand-specific update steps.

**Triggers:** `/driver-gpu`, `GPU driver`, `graphics driver`, `NVIDIA driver`, `AMD driver`, `update GPU`

---

### [`/driver-backup`](./driver-backup/SKILL.md) — Driver Backup

Export all current drivers to a dated folder on the Desktop before making changes.

**Triggers:** `/driver-backup`, `backup drivers`, `save drivers`, `export drivers`, `backup before update`

---

### [`/driver-rollback`](./driver-rollback/SKILL.md) — Driver Rollback

Roll back a recently updated driver to its previous version. Lists recent driver changes and guides rollback.

**Triggers:** `/driver-rollback`, `rollback driver`, `undo driver update`, `driver broke after update`

---

### [`/driver-clean`](./driver-clean/SKILL.md) — Driver Cleaner

Remove old, duplicate, and unused driver packages from the Windows Driver Store to free disk space.

**Triggers:** `/driver-clean`, `clean drivers`, `remove old drivers`, `driver cleanup`, `free space from drivers`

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
system-doctor/
├── tune/
│   └── SKILL.md
├── driver-report/
│   └── SKILL.md
├── driver-audit/
│   └── SKILL.md
├── driver-issues/
│   └── SKILL.md
├── driver-update/
│   └── SKILL.md
├── driver-gpu/
│   └── SKILL.md
├── driver-backup/
│   └── SKILL.md
├── driver-rollback/
│   └── SKILL.md
└── driver-clean/
    └── SKILL.md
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
