# Install the MedICS Agent Skill

This skill folder contains instructions for a compatible coding agent. It does not contain the MedICS application, the `medics` CLI executable, Python dependencies, or extension packages. Install the skill and the MedICS runtime as separate components.

## Install into Codex or Claude Code

Install or verify the MedICS runtime first using the instructions in [Install or locate MedICS separately](#install-or-locate-medics-separately). The runtime is shared by Codex and Claude Code; install it once on the machine. Then run the relevant Skill command from the project directory where the Skill should be installed.

**Codex:**

```powershell
npx.cmd skills add Medical-Image-Computing-Suite/MedICS_Skill --skill medics --agent codex --project
```

**Claude Code:**

```powershell
npx.cmd skills add Medical-Image-Computing-Suite/MedICS_Skill --skill medics --agent claude-code --project
```

These examples use project scope. Replace `--project` with `--global` for user scope. On shells where `npx` runs directly, the `.cmd` suffix can be omitted. Install from a trusted repository revision and start a new agent session after installation.

## Manual installation

Copy the complete `skills/medics` directory, including `SKILL.md` and `references/`, to the target location:

| Agent | Project scope | User scope |
| --- | --- | --- |
| Codex | `.agents/skills/medics/` | `~/.agents/skills/medics/` |
| Claude Code | `.claude/skills/medics/` | `~/.claude/skills/medics/` |

On Windows, `~` means the user's home directory. For example, Codex user scope is `%USERPROFILE%\.agents\skills\medics\`, and Claude Code user scope is `%USERPROFILE%\.claude\skills\medics\`.

## Install or locate MedICS separately

The Skill commands above do not install the MedICS runtime. Install MedICS once on the machine where the agent will run. For the supported desktop setup, use the [official MedICS installer](https://medical-image-computing-suite.github.io/get-started.html). It installs a portable Python runtime and creates the MedICS launcher. Direct commands:

```powershell
Invoke-WebRequest -Uri "https://medical-image-computing-suite.github.io/installer/install.bat" -OutFile "$env:TEMP\medics-install.bat"; & "$env:TEMP\medics-install.bat"
```

```sh
curl -fsSL https://medical-image-computing-suite.github.io/installer/install.sh | bash
```

If you already manage a Python environment, MedICS requires Python 3.11 or later. Create and activate it, then install the runtime from PyPI:

```sh
python -m venv .venv
# macOS or Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install medics
```

On Windows, if `python` does not select Python 3.11 or later, use the matching launcher, for example `py -3.11 -m venv .venv` and then `.venv\Scripts\python.exe -m pip install medics`.

The agent needs shell access to the `medics` executable from the environment where the runtime is installed. Open a new terminal if the installer changed PATH. Verify and launch MedICS with:

```sh
medics --help
medics tool --status
medics
```

If the shell cannot find `medics`, configure PATH or start the agent from the environment where MedICS is installed. The skill installer does not repair PATH and does not install application dependencies.

For a live GUI workspace, MedICS must be running and the CLI must be able to attach to its session bus. Use `--session required` when the task depends on the currently open GUI workspace. Headless CLI calls do not share persistent GUI memory.

## Trust and permissions

Review a skill before installing it. The MedICS skill instructs the agent to run local commands and access user-selected imaging files. MedICS permissions still govern CLI tool calls; the skill itself is not a permission boundary. Follow the user's project and data-handling rules, preserve source images, and do not expose PHI in prompts, logs, or generated reports.
