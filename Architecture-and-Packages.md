# Architecture & Packages

PyCommander is a small monorepo of cooperating packages plus a thin runtime that locates and runs the bundled Simplicity Commander executable. This page explains how the pieces fit together — useful if you are contributing, debugging an installation, or just curious about what happens under the hood.

## The package family

```
silabs-pycommander            (recommended package; command + Python API)
├── silabs-pycommander-cli     (CLI executable + Python API implementation)
│   └── silabs-pycommander-core
└── silabs-pycommander-gui     (GUI executable only)   [extra: gui]
    └── silabs-pycommander-core

silabs-pycommander-core        (the actual Python framework — no executable)
```

- **`pycommander-core`** contains all the real logic: the `CommanderBase` class, the command modules, the high-level `Adapter`/`Target`/`AemStreamBase` classes, the console stream bases and output sink, the subprocess `Runner`, the typed dataclasses, and the error types. It contains **no** Commander executable and is not usable on its own.
- **`pycommander-cli`** supplies the CLI executable and Python API implementation. Run its executable with `python -m pycommander_cli`; it is a dependency of the recommended package.
- **`pycommander-gui`** supplies the GUI executable only. Run it with `python -m pycommander_gui`. Its old API imports are deprecated compatibility shims and require the CLI package.
- Both executable packages bundle a platform-specific Commander archive under an `_archive/` resource directory and depend on the shared core.
- **`pycommander`** is the recommended end-user package. It depends on `pycommander-cli`, provides the `pycommander` command and Python API, and optionally installs the GUI package through the `[gui]` extra.

### Flavor selection

The Python API import always resolves to the CLI implementation:

```python
from pycommander import Commander
```

The `pycommander` command dispatches CLI arguments to the CLI executable. With the GUI package installed, no arguments or the first argument `gui` launch the GUI; other arguments still use the CLI. The GUI package is not part of the Python API path. If the API backend is missing, install `silabs-pycommander`. Avoid direct API imports from `pycommander_cli`; imports from `pycommander_gui` are deprecated and will be removed in a future version.

## How the bundled executable is found

Pure-Python though it is, each flavor wheel carries a platform-specific Commander archive. On first use, `pycommander_core._ensure_commander.ensure_commander()` makes sure the executable exists:

1. It locates the bundled archive (`*.zip` on macOS/Windows, `*.tar.bz` on Linux) inside the flavor package's `_archive/` resources.
2. It computes a short SHA-256 hash of that archive.
3. It extracts the archive (if not already present) into a per-user cache directory: `user_cache_dir("pycommander", "silabs") / <archive-hash>`. The hash in the path means a new Commander version lands in a fresh directory and is re-extracted automatically. This means that multiple versions of PyCommander, each referencing different Commander versions, can coexist safely on your system.
4. It returns the path to the platform-specific executable inside that cache.

Extraction is platform-aware: `ditto` on macOS, `tar` on Linux, and PowerShell `Expand-Archive` on Windows. The executable's expected relative path per platform lives in `pycommander_core.paths`:

| Platform | CLI executable | GUI executable |
| --- | --- | --- |
| Windows | `Simplicity Commander CLI/commander-cli.exe` | `Simplicity Commander/commander.exe` |
| macOS | `Commander-cli.app/Contents/MacOS/commander-cli` | `Commander.app/Contents/MacOS/commander` |
| Linux | `commander-cli/commander-cli` | `commander/commander` |

The Python API uses the bundled CLI executable. You can bypass archive lookup by passing an explicit `executable_path=` to `Commander`, which is handy for testing against a specific Commander build.

## How commands run

All hardware/CLI interaction funnels through `pycommander_core.runner.Runner`:

- **`run(*args, json_format=True)`** runs Commander **synchronously** via `subprocess.run(...)`. When `json_format` is true (the default), `--json` is appended so output can be parsed as JSON. The call uses a timeout (default **300 seconds**, `CommanderBase.default_timeout_s`).
  - A `TimeoutExpired` becomes a Python `TimeoutError`.
  - A non-zero exit becomes a typed exception: return code `-1`/`255` → `PyCommanderInputError`, `-2`/`254` → `PyCommanderRuntimeError`, anything else → `PyCommanderError`. See [[Error-Handling]].
- **`open(*args)`** starts Commander **asynchronously** (a `subprocess.Popen`) for streaming use cases such as `AemStream` and the [[Console-Streams]]. The runner can then `sendCtrlC`, `terminate`, `kill`, `wait`, and gracefully `close` the process. Standard input is disconnected; console streams can send only their constructor's startup `command` option.
- **Console output.** Each console stream passes a private `--outfile` pipe to Commander so device bytes stay separate from process status on stdout. The sink uses an inherited pipe on POSIX and a local named pipe on Windows. `ConsoleStream` reads device bytes in chunks and raises `RuntimeError` for Commander `ERROR:` status lines.
- **Logging.** If a `log_file_path` was supplied, every invocation is appended to the log with a timestamp. See [[Logging]]. This logging is separate from Commander's built-in logging.
- **Windows niceties.** On Windows the runner sets `CREATE_NO_WINDOW`, suppresses the GPF crash dialog, and uses `CREATE_NEW_PROCESS_GROUP` for async processes (so Ctrl-Break can be delivered).

## The command layer

`CommanderBase.__init__` instantiates one command object per CLI suite and attaches it as an attribute, deriving the attribute name from the class name:

```
AdapterCommand  -> commander.adapter
FlashCommand    -> commander.flash
DeviceCommand   -> commander.device
...
```

Each command class subclasses `BaseCommand`, which provides helpers for assembling CLI arguments — connection options (`--serialno`/`--ip`/`--identifybyserialport`), debug options (`--speed`/`--tif`/`--irpre`/`--drpre`), the `--device` option, and value formatters for ranges, patches, regions, tokens and ELF sections. Each public method builds an argument list and calls `self._run(...)`, which returns the parsed-JSON `dict`.

`BaseCommand` and `CommanderBase.runCommand()` share the `_utils.kwargs_to_args()` converter. It handles the named connection/debug/device aliases first, then forwards remaining keywords as CLI options: `True` adds a bare flag, `False` and `None` are omitted, and other values are stringified as `--name value`. Explicit command parameters are still assembled by their command methods. See [Passing arbitrary CLI options](Python-API-Overview#passing-arbitrary-cli-options) for the public behavior.

The full surface is documented in the [[Command-Reference]].

## The high-level layer

On top of the command layer sit task-oriented helpers and live streams. The helpers parse Commander's JSON into the typed dataclasses in [[Data-Types]]:

- **`AdapterBase`** → flavor `Adapter` — adapter info, reset, firmware upgrade, supply voltage, VCOM, energy analysis.
- **`Target`** — target info, flashing, erasing, reading memory, CTUNE, protection, security, keys, region config, SE firmware.
- **`AemStreamBase`** → flavor `AemStream` — an iterable, unbounded AEM measurement stream.
- **`ConsoleStream`** → flavor `SwoConsoleStream`, `RttConsoleStream`, `VcomConsoleStream`, and `VuartConsoleStream` — iterable, read-only target console captures. See [[Console-Streams]].

## Repository layout

```
pycommander/
├── README.md
├── CODE_OF_CONDUCT.md
├── archives/                       # platform Commander archives used at release time
├── scripts/
│   └── run_tests.py                # discovers & runs all package test suites
├── .github/workflows/
│   ├── unittest-and-coverage.yml
│   └── build-wheels-and-publish.yml
└── packages/
    ├── pycommander/                # recommended package and `pycommander` command
    ├── pycommander-cli/            # CLI executable and Python API implementation
    ├── pycommander-gui/            # GUI executable
    └── pycommander-core/           # the framework
        └── src/pycommander_core/
            ├── commander_base.py   # CommanderBase
            ├── adapter_base.py     # AdapterBase
            ├── target.py           # Target
            ├── aemstream_base.py   # AemStreamBase
            ├── consolestream.py    # shared console capture lifecycle
            ├── consoleoutfile.py   # cross-platform device-output pipe
            ├── *consolestream_base.py # SWO, RTT, VCOM, VUART options
            ├── runner.py           # subprocess Runner
            ├── types.py            # dataclasses / enums
            ├── errors.py           # exception hierarchy
            ├── paths.py            # per-platform executable paths
            ├── _ensure_commander.py# extract bundled executable
            └── commands/           # one module per CLI suite
```

See [[Contributing-and-Development]] for how these are tested.
