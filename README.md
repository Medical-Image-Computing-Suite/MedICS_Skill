# MedICS Agent Skill

Portable Agent Skill instructions for coding agents that use MedICS tools and Python APIs.

## Install

```sh
npx skills add Medical-Image-Computing-Suite/MedICS_Skill --skill medics
```

Choose Codex, Claude Code, or another supported agent and select project or user scope. The package includes the skill and its references. It does not install the MedICS runtime. For the supported desktop setup, use the [official MedICS installer](https://medical-image-computing-suite.github.io/get-started.html); an existing Python 3.11+ environment can use `python -m pip install medics`. See [`skills/medics/references/install.md`](skills/medics/references/install.md) for commands and verification, and [`skills/medics/references/python-sdk.md`](skills/medics/references/python-sdk.md) for SDK use.

Start a new agent session after installation. Review the skill before use because it instructs agents to run local commands and access user-selected imaging files.
