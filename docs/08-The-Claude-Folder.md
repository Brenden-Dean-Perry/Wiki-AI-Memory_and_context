# The .claude Folder

[← AI Memory and Context](../README.md) | [Previous: Long-Running Agents](07-Long-Running-Agents.md) | [Next: Risks and Evaluation →](09-Risks-and-Evaluation.md)

> **In short:** `.claude` holds Claude Code's instructions, settings, and saved notes. Part of it is memory, and part of it is ordinary configuration.

`.claude` is where **Claude Code**, Anthropic's coding agent, keeps its configuration and its local data.

**Is it related to memory? Yes, but it isn't only memory.** It holds instructions, saved notes, and session history, which are all kinds of external memory. It also holds settings and automation, which aren't. Nothing in it retrains the model. The files matter because Claude Code reads them and either adds them to the context or acts on them.

You don't have to create any of this by hand. Claude Code makes the home folder itself, and running `/init` in a project writes a first `CLAUDE.md` for you. Most people only ever edit `CLAUDE.md` and `settings.json`.

The folder is a good real-world example of the ideas in this guide. Other coding agents have similar folders and files.

## There are two of them

| | Project folder | Home folder |
| --- | --- | --- |
| **Location** | `your-project/.claude/` | `~/.claude/` (on Windows, `%USERPROFILE%\.claude`) |
| **Applies to** | This project | All your projects on this computer |
| **Shared?** | Mostly yes, through Git | No, it is personal |
| **Holds** | Team configuration | Personal configuration, saved memory, and session data |

```text
your-project/
├── CLAUDE.md                 project instructions (can also be in .claude/)
├── CLAUDE.local.md           your private project notes (don't commit)
└── .claude/
    ├── settings.json         permissions, hooks, and other settings
    ├── settings.local.json   your personal overrides (don't commit)
    ├── rules/                instructions split by topic or file type
    ├── skills/               step-by-step procedures, loaded when needed
    ├── agents/               subagent definitions
    └── agent-memory/         notes kept by subagents

~/.claude/
├── CLAUDE.md                 your instructions for every project
├── settings.json             your settings for every project
├── rules/, skills/, agents/  personal versions of the above
├── projects/<project>/
│   ├── memory/               auto memory: notes Claude writes for itself
│   └── <session>.jsonl       transcript of each session
├── tasks/                    task lists
├── plans/                    plans Claude wrote before starting work
└── file-history/             copies of files from before Claude edited them
```

This shows the parts that matter here. The [official reference](https://code.claude.com/docs/en/claude-directory) lists every file.

## How it maps to types of memory

| Item | Type from [Types of Memory](03-Types-of-Memory.md) | Written by | Loaded |
| --- | --- | --- | --- |
| `CLAUDE.md` | Procedural and semantic | You | Every session |
| `rules/` | Procedural | You | Every session, or only for matching files |
| `skills/` | Procedural | You | Short descriptions at the start; the full text when used |
| `memory/` (auto memory) | Semantic, mostly | Claude | The index every session; details on demand |
| `<session>.jsonl` | Episodic | Claude Code | When you resume that session |
| `tasks/`, `plans/` | Task state | Claude and Claude Code | During the work |
| `settings.json`, hooks | Not memory | You | Applied by the program |

## CLAUDE.md: what you tell Claude

`CLAUDE.md` is a Markdown file with instructions that would otherwise need repeating in every session:

```markdown
# Shop API

- Run tests with `dotnet test`. They need a local Redis server.
- API handlers are in `src/Api/Handlers/`.
- Never edit files in `src/Generated/`. Change the schema and run `make generate`.
```

Files are combined, not replaced. The order runs from general to specific: your organization's file, then yours, then the project's. A `CLAUDE.md` in a subfolder loads only when Claude works with files there. If two files contradict each other, there is no guaranteed winner, so keep them consistent.

Because the file is in every request, its length has a constant cost. The [documentation](https://code.claude.com/docs/en/memory) suggests staying under 200 lines. Good candidates are things Claude can't work out from the code: commands, conventions, and traps.

**`AGENTS.md`** is a similar file that many coding agents share. By default, Claude Code reads it if there is no `CLAUDE.md`.

## Auto memory: what Claude tells itself

As it works, Claude can save notes for later sessions, such as corrections you gave it, your preferences, and project decisions. It uses the index design from [Types of Memory](03-Types-of-Memory.md#how-it-loads-always-or-on-demand):

```text
memory/
├── MEMORY.md            index with one line per memory, loaded at the start
├── user_role.md         details, read when needed
└── feedback_testing.md  details, read when needed
```

Only the first 200 lines or 25 KB of `MEMORY.md` are loaded, whichever comes first. The files are ordinary Markdown on your computer. Use the `/memory` command to view, edit, or delete them, or to turn the feature off.

| | `CLAUDE.md` | Auto memory |
| --- | --- | --- |
| **Written by** | You | Claude |
| **Contains** | Rules and instructions | Things learned along the way |
| **Shared with the team** | Yes, through Git | No, it stays on your computer |

## Guidance is not enforcement

This is the most important practical point about the folder:

| Kind | Examples | What happens |
| --- | --- | --- |
| **Guidance** | `CLAUDE.md`, rules, skills, auto memory | Added to the context. Claude tries to follow it, but might not |
| **Enforcement** | Permissions and hooks in `settings.json` | Carried out by the program, whatever the model decides |

A **hook** is a script that runs at a fixed point, such as before a tool is used. "Never touch the production config" in `CLAUDE.md` is a request. A permission rule that denies the edit is a lock. This is the same difference as informing and guaranteeing in [State Management](05-State-Management.md#what-counts-as-state).

## What happens during a session

```mermaid
flowchart TB
    S["Session starts"] --> L["Loaded: CLAUDE.md, general rules,<br/>memory index, skill descriptions"]
    L --> W["Work: files read, commands run"]
    W --> O["Loaded when needed: rules for matching files,<br/>skills, memory details"]
    O --> W
    W --> N["Saved: transcript, notes, tasks"]
    N --> W
    W -->|"context nearly full"| C["Compaction"]
    C --> R["Read again from disk: project CLAUDE.md,<br/>general rules, memory index"]
    R --> W
```

[Compaction](04-Context-Management-Strategies.md#compaction-summarization) shows why files are more dependable than conversation. After it, Claude Code reads the project's root `CLAUDE.md` and the memory index from disk again, so they come back complete. Something you said only in chat survives only if the summary kept it. **If an instruction must last, put it in a file.**

To see what is using your context at any time, run `/context`.

## What to commit, and what to protect

- **Commit** the project's `CLAUDE.md`, `settings.json`, `rules/`, `skills/`, and `agents/`, so that the team shares them.
- **Don't commit** `CLAUDE.local.md` or `settings.local.json`.
- **Treat `~/.claude/` as private.** Transcripts are plain, unencrypted text. If Claude reads a file or a command prints a password, it can end up in a transcript. By default, Claude Code deletes them after 30 days, although transcripts from the desktop app and auto memory are kept.
- **Review `.claude/` in projects you didn't write.** Its instructions influence the agent, and its hooks can run commands on your computer.

## Key points

- `.claude` holds configuration and external memory for Claude Code. The model itself doesn't change.
- The project folder is for the team, and the home folder is for you.
- `CLAUDE.md` is written by you, and auto memory is written by Claude.
- Instructions guide, while permissions and hooks enforce.
