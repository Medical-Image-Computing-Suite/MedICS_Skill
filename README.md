# MedICS Agent Skill

Portable Agent Skill instructions for coding agents that use MedICS tools and Python APIs.

## Install

```sh
npx skills add Medical-Image-Computing-Suite/MedICS_Skill --skill medics
```

Choose Codex, Claude Code, or another supported agent and select project or user scope. The package includes the skill and its references. It does not install the MedICS application, CLI, Python dependencies, or extensions; see [`skills/medics/references/install.md`](skills/medics/references/install.md) and [`skills/medics/references/python-sdk.md`](skills/medics/references/python-sdk.md).

Start a new agent session after installation. Review the skill before use because it instructs agents to run local commands and access user-selected imaging files.
