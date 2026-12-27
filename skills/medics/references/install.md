# Install the MedICS Agent Skill

This skill folder contains instructions for a compatible coding agent. It does not contain the MedICS application, the `medics` CLI executable, Python dependencies, or extension packages. Install the skill and the MedICS runtime as separate components.

## Install from the MedICS repository

From a project directory, run:

```sh
npx skills add Medical-Image-Computing-Suite/MedICS_Skill --skill medics
```

Choose the target agent and project or user scope when prompted. Install from a trusted repository revision. Start a new agent session after installation so it discovers the skill.

## Manual installation

Copy the complete `skills/medics` directory, including `SKILL.md` and `references/`, to the target location:

| Agent | Project scope | User scope |
| --- | --- | --- |
| Codex | `.agents/skills/medics/` | `~/.agents/skills/medics/` |
| Claude Code | `.claude/skills/medics/` | `~/.claude/skills/medics/` |

On Windows, `~` means the user's home directory. For example, Codex user scope is `%USERPROFILE%\.agents\skills\medics\`, and Claude Code user scope is `%USERPROFILE%\.claude\skills\medics\`.

## Install or locate MedICS separately

The agent needs shell access to the `medics` executable. After MedICS is installed, open a new shell and check:

```sh
medics --help
medics tool --status
```

If the shell cannot find `medics`, configure PATH or start the agent from the environment where MedICS is installed. The skill installer does not repair PATH and does not install application dependencies.

For a live GUI workspace, MedICS must be running and the CLI must be able to attach to its session bus. Use `--session required` when the task depends on the currently open GUI workspace. Headless CLI calls do not share persistent GUI memory.

## Trust and permissions

Review a skill before installing it. The MedICS skill instructs the agent to run local commands and access user-selected imaging files. MedICS permissions still govern CLI tool calls; the skill itself is not a permission boundary. Follow the user's project and data-handling rules, preserve source images, and do not expose PHI in prompts, logs, or generated reports.
