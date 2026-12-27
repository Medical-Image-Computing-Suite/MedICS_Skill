# MedICS Python Environment and SDK

## Separate the agent from the MedICS runtime

Codex or Claude Code can run its own shell and Python interpreter. Installing this skill does not install MedICS into that interpreter. A Python import such as `from medics.utils.fileIO import FileIO` works only when the script runs in a Python environment that has a compatible MedICS package and its dependencies installed.

Prefer the `medics tool` CLI for one-off MedICS operations. It provides the canonical catalog, session routing, and MedICS tool permission checks. Use the Python SDK when the user needs a reusable Python script or extension that runs in a known MedICS Python environment.

## Identify the interpreter before using the SDK

Do not assume that `python`, `python3`, or the agent's configured interpreter is the MedICS interpreter. Do not infer the interpreter from the location of a `medics` launcher: packaged launchers, virtual environments, and platform installers can use different layouts.

Use the Python executable provided by the user's MedICS installation or its documented development environment. If MedICS was installed into an activated virtual environment, activate that same environment before running the script. If the runtime location is unknown, ask the user or use the CLI instead of guessing or installing MedICS into an unrelated environment.

Once the intended interpreter is selected, verify that it imports MedICS:

```sh
python -c "import sys, medics; print(sys.executable); print(medics.__file__)"
```

Replace `python` with the selected executable. On Windows PowerShell, use the full executable path when the environment is not activated:

```powershell
& 'C:\path\to\medics-python.exe' -c "import sys, medics; print(sys.executable); print(medics.__file__)"
```

If the probe fails, the script is not running in a compatible environment. Do not silently pip-install a second copy of MedICS or its large imaging dependencies. Follow the install method for the user's MedICS distribution or use `medics tool`.

## Check the installed API

API signatures can vary by MedICS release. Use the live CLI catalog for supported operations and inspect the exact Python method in the matching environment before generating code:

```sh
medics tool fileio --args-json '{"action":"list"}' --session auto
medics tool fileio --args-json '{"action":"describe","method":"read_image_file"}' --session auto
```

Then inspect Python signatures in the selected MedICS interpreter if needed:

```sh
python -c "import inspect; from medics.utils.fileIO import FileIO; print(inspect.signature(FileIO.read_image_file))"
```

Use the documented, exported API. Do not rely on private helpers or signatures copied from another release.

## Example

```python
from medics.utils.fileIO import FileIO

image = FileIO.read_image_file(r"C:\MedICS\data\input.tif")
if image is None:
    raise FileNotFoundError("MedICS could not read the requested image")
```

Run the script with the verified MedICS interpreter. FileIO SDK calls use that process's filesystem context and do not automatically access the current GUI workspace.

## Runtime and permission boundary

Python SDK calls execute in the script's process. They do not pass through the CLI ToolRuntime/Gatekeeper, do not use `--session`, and do not automatically see GUI workspace variables. Use CLI tools for live workspace access and for operations that should be governed by MedICS CLI permissions. Only execute generated scripts when the user asked for execution and the script's inputs and outputs are clear.

When running a script directly, use explicit input and output paths, preserve source files, report errors, and avoid logging patient-identifying data. For live GUI file operations through the CLI, use absolute paths because the GUI process may have a different working directory.
