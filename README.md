# MedICS Agent Skill

Portable Agent Skill instructions for coding agents that use MedICS tools and Python APIs.

## Install MedICS runtime first

If MedICS is not already installed, set it up once before installing the Skill. The [official desktop installer](https://medical-image-computing-suite.github.io/get-started.html) is recommended. On Windows PowerShell:

```powershell
Invoke-WebRequest -Uri "https://medical-image-computing-suite.github.io/installer/install.bat" -OutFile "$env:TEMP\medics-install.bat"; & "$env:TEMP\medics-install.bat"
```

On macOS or Linux, use the official installer shown on the install page. If you already manage a Python 3.11+ environment, install from PyPI with `python -m pip install medics`. Open a new terminal if PATH changed, then verify the runtime with `medics --help`.

## Install the Skill

Install the Skill into the current project with the command for your agent:

**Codex**

```powershell
npx.cmd skills add Medical-Image-Computing-Suite/MedICS_Skill --skill medics --agent codex --project
```

**Claude Code**

```powershell
npx.cmd skills add Medical-Image-Computing-Suite/MedICS_Skill --skill medics --agent claude-code --project
```

These commands install the Skill and its references. The runtime prerequisite above is shared by both agents. See [`skills/medics/references/install.md`](skills/medics/references/install.md) for all platform commands and [`skills/medics/references/python-sdk.md`](skills/medics/references/python-sdk.md) for SDK use. For user-wide Skill installation, replace `--project` with `--global`.

Start a new agent session after installation. Review the skill before use because it instructs agents to run local commands and access user-selected imaging files.
