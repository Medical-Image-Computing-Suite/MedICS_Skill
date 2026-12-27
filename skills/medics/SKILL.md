---
name: medics
description: Use MedICS for medical imaging code and workflows. Activate when writing or running Python that imports MedICS, reading or writing imaging files through FileIO, using MedICS workspaces or extensions, or asking MedICS to analyze images.
---

# MedICS

This folder is a portable Agent Skill. It teaches a coding agent how to use an already installed MedICS runtime; it does not install MedICS, its Python dependencies, extensions, or the `medics` executable. See [install.md](references/install.md) for agent installation and [python-sdk.md](references/python-sdk.md) before writing or running Python that imports MedICS.

Use the installed `medics` CLI as the canonical interface to MedICS tools. Do not connect to a separate MedICS MCP server or install another MedICS bridge. The agent's shell must be allowed to run `medics`. Check `medics --help` if the command is missing, and explain that MedICS runtime installation and PATH setup are separate from installing this skill.

For ordinary project code, use the coding agent's own file tools. Use the MedICS CLI when the task needs MedICS runtime services, FileIO, workspace data, extension methods, or measurements. Do not assume that the Python interpreter used by the coding agent has MedICS installed.

## Tool catalog and calls

List the active catalog and JSON input schemas with:

```sh
medics tool --session auto
```

The no-option form returns the complete catalog. For a bounded searchable page,
use `--search`, `--offset` (zero-based), and `--limit` (1 to 50, default 8
when any page option is supplied):

```sh
medics tool --search workspace --offset 0 --limit 8 --session auto
medics tool --offset 8 --limit 8 --session auto
```

Paged entries retain their complete input schemas. To retrieve one tool's full
schema without paging or truncation, use exact lookup:

```sh
medics tool --describe workspace --session auto
```

Invoke a listed tool by its exact catalog name and pass arguments as one JSON object:

```sh
medics tool NAME --args-json '<JSON object>' --session auto
```

Use only names and argument keys shown by the catalog. Check the process exit status, `isError`, and returned `content` or `structuredContent`. Report measurements with the returned units and acknowledge missing calibration. Preserve input files unless the user requests changes. The `fileio` entry is a catalog tool: invoke it by name through `medics tool`, using its listed argument schema.

For a live GUI call whose arguments include a filesystem path, pass an absolute path. The GUI process can have a different working directory from the CLI, and the CLI does not change the host process working directory.

## Session selection and status

`--session` accepts `auto`, `none`, `required`, or `start`; it defaults to `auto`.

- `auto`: attach to the live GUI session when available, otherwise use a headless runtime.
- `none`: use a headless runtime without attaching to a GUI.
- `required`: require the live GUI session; use this when the operation must affect its current workspace or UI state.
- `start`: start MedICS if needed, wait for its session bus, then continue with the requested catalog, call, or stream operation. If readiness times out, the CLI returns an error. Use `--start` by itself to start MedICS and report its session status.

Check the live GUI transport with `medics tool --status`. Start it if needed with `medics tool --start`; this starts MedICS and waits for its session bus. Interactive GUI state belongs to that live CLI transport. Headless calls do not share persistent in-memory state.

## Read-only calls and streams

Use `medics tool --read-only` to list or invoke only tools marked Plan-safe. This is the supported read-only filter for CLI calls.

For large arguments or repeated calls, `medics tool --stream --session auto` reads newline-delimited JSON requests, each with `name` and optional `arguments`, and emits one JSON result per line. Send a request on stdin and read its result from stdout. `--stream` cannot be combined with a tool name or `--args-json`; use `--session start --stream` to start MedICS before processing the stream.

Each stream request is sent through the same selected live or headless runtime. A headless stream keeps one runtime process open, so process-local state persists only for tools that support it; it does not create a live GUI workspace.

List the live workspace variables with the `workspace` catalog tool:

```sh
medics tool workspace --args-json '{"action":"list_vars"}' --session auto
```

## FileIO

FileIO is available through the allowlisted `fileio` catalog tool. Use `action: "list"` to get signatures, `action: "describe"` with a `method` to get details, and `action: "call"` with a `method` and `arguments` to invoke it. The default action is `call`. Use only the fields in the catalog schema.

```json
{"action":"list"}
{"action":"describe","method":"write_json_file"}
{"method":"write_json_file","arguments":{"file_path":"C:\\MedICS\\data\\result.json","data":{"status":"ready"}}}
{"method":"read_json_file","arguments":{"file_path":"C:\\MedICS\\data\\input.json"}}
{"action":"call","method":"read_image_file","arguments":{"fn":"C:\\MedICS\\data\\image.png"}}
```

The first two examples discover and describe methods. The write and JSON read calls use the verified `FileIO.write_json_file(file_path, data)` and `FileIO.read_json_file(file_path)` signatures. `read_image_file` takes `fn` (not `file_path`) and an optional `color_mode`. For live calls, use absolute paths because the operation runs in the GUI process, whose working directory can differ from the CLI caller. FileIO follows the selected session routing: live GUI when attached, headless CLI runtime otherwise.

Small binary results are returned as base64. Large binary results and arrays return metadata summaries; supported readers may return `null` when a file is missing or cannot be read. Treat `null` as a read result, not as proof that the file contains an empty image.

The reusable Python SDK is available to scripts and extensions in a compatible MedICS Python environment. Before generating or running SDK code, follow [python-sdk.md](references/python-sdk.md) and inspect the matching installed API signatures. For example:

```python
from medics.utils.fileIO import FileIO

data = FileIO.read_med_file("workspace.med")
```

Python SDK calls operate in the script's process and filesystem context. They do not attach to the live GUI session or inherit CLI session routing and approvals. Use the CLI when the operation needs the current GUI workspace or UI state.

## Data processing

`data_processing` exposes the allowlisted computational methods of `DataProcessing`. Discover the signatures and limitations with `action: "list"`, then inspect a method with `action: "describe"`. Calls accept numeric arrays encoded as `{"__ndarray__":[...],"dtype":"float32"}`; plain nested lists are converted to ndarrays for parameters annotated as ndarray. Use `{"__npy_file__":"C:\\MedICS\\data\\input.npy"}` for `.npy` input, loaded with `allow_pickle=False` and limited to 100 MB. Live workspace references use `{"__workspace__":"variable_name"}` or `workspace://variable_name`; inputs are copied before processing.

Example deterministic call:

```sh
medics tool data_processing --args-json '{"method":"mat2gray","arguments":{"mat":[[0,1],[2,3]]}}' --session none
```

`output_npy` writes a single non-object ndarray result to a `.npy` file; `store_as` places a result in the live GUI workspace. Both require user approval, and read-only mode blocks them. The allowlist excludes filesystem enumeration, UI helpers, arbitrary imports, and evaluation. Large arrays are summarized in JSON responses; curves and ordinary numeric structures are returned within the shared FileIO codec's response limits. Computational results are not model-generated measurements.

## Extension tools

Use the grouped `extension_tools` catalog entry to discover tools contributed by installed extensions. `action: "list"` reports each extension's loaded state and currently available exposed methods; `action: "describe"` returns one method's signature and JSON schema; `action: "call"` invokes it through its existing individual CLI tool route.

```sh
medics tool extension_tools --args-json '{"action":"list"}' --session auto
medics tool extension_tools --args-json '{"action":"describe","extension":"Example Extension","function":"echo"}' --session auto
medics tool extension_tools --args-json '{"action":"call","extension":"Example Extension","function":"echo","arguments":{"message":"hello"}}' --session auto
```

Only methods allowed by the current extension exposure policy and present in the enabled CLI catalog are listed or callable. An installed extension must be loaded first; use `extension_admin` with `action: "load"` when the list says it is not loaded. Direct extension tool names remain available in the catalog.

## MCP boundary

MedICS exposes its own tools to Codex and OpenCode through the CLI described above. MedICS may separately act as an MCP client for optional third-party servers configured by the user; that outbound client feature does not replace the CLI for MedICS tools. MedICS no longer ships its own MCP server.

## Installation

Install this skill folder into the agent's skill directory; install MedICS separately. Project install keeps the skill with a repository, while user install makes it available across repositories.

```sh
npx skills add Medical-Image-Computing-Suite/MedICS_Skill --skill medics
```

The installer prompts for a supported agent and scope. For manual installation, copy the whole `skills/medics` folder, preserving `SKILL.md` and `references/`, into one of these locations:

| Agent | Project | User |
| --- | --- | --- |
| Codex | `.agents/skills/medics/` | `~/.agents/skills/medics/` |
| Claude Code | `.claude/skills/medics/` | `~/.claude/skills/medics/` |

Start a new agent session after installation. The MedICS runtime and its Python environment remain separate prerequisites.
