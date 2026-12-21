# gemini-skills

Umbrella repository containing all personal Gemini skills as Git submodules, making it easy to clone, update, share with friends, or set up on another account in one command.

## Included Skills

| Submodule Path | Skill Name | Description |
| --- | --- | --- |
| `skills/blind-visual-qa-swarm` | `blind-visual-qa-swarm` | Autonomous multi-round visual QA with stateless Blind Judge subagents, Cloud VM screenshot materialization, CI gates, and auto-commits. |
| `skills/gemini-desktop-ctl` | `gemini-desktop-ctl` | Concurrency-safe high-level CLI and skill for controlling macOS Gemini Desktop over Orca computer use (multi-subagent orchestration, model switcher, `--tg-confirm`, auto-retry). |
| `skills/gemini-loop` | `gemini-loop` | Multi-round adversarial audit loops using identical-panel (`N>=2`) stateless Blind Judges with Dual Termination Gate (`min_loops` + `target_score`). |
| `skills/gemini-orca-skills` | `orca-bridge` | Connect to and control the local macOS Orca desktop app via its Unix domain socket RPC (`skills/orca-bridge/SKILL.md`). |
| `skills/human-demo-recorder` | `human-demo-recorder` | Record natural OS-level software and web app walkthrough demos on macOS with CoreGraphics cursor/keyboard, proportional subtitle pacing, and dual MP4 output. |

## Quick Start

Clone the umbrella repo together with all submodules:

```bash
git clone --recurse-submodules git@github.com:himanusia/gemini-skills.git
cd gemini-skills
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

Pull the latest commits across all skill submodules:

```bash
git submodule update --remote --merge
```

## Installing Skills in Gemini

Import each skill's `SKILL.md` (or skill folder when it includes `scripts/` or `references/`, such as `skills/gemini-orca-skills/skills/orca-bridge`) through Gemini's Skills Manager or by pointing Gemini at this cloned repo.
