# Installation

## Requirements

- **Python 3.10 or newer.**
- **SEGGER J-Link drivers** must be installed on your system. Simplicity Commander uses them to communicate with the adapter. Without them, commands that touch hardware will fail.

You do **not** need to install Simplicity Commander separately. The PyCommander wheels bundle a platform-appropriate copy of the Simplicity Commander executable and extract it on first use (see [[Architecture-and-Packages]] for the details).

### Supported platforms

PyCommander ships platform-specific wheels for:

| Platform | Architecture |
| --- | --- |
| macOS | arm64 |
| Windows | x86 (x64) |
| Linux | x86_64 |
| Linux | aarch64 |
| Linux | aarch32 (armv7) |

## Installing

The recommended way to install PyCommander is the **`silabs-pycommander` package**. It provides the supported Python API and `pycommander` command:

```bash
pip install "silabs-pycommander"
```

This installs the CLI executable and the Python API. The Python API always uses the CLI executable.

### Installing the GUI executable

To additionally install the **GUI** version of Simplicity Commander, use the `gui` extra:

```bash
pip install "silabs-pycommander[gui]"
```

This installs the GUI executable alongside the CLI. With the GUI extra installed, the `pycommander` command with no arguments or with `gui` launches the GUI:

```bash
pycommander
pycommander gui
```

To launch it explicitly, use `python -m pycommander_gui`.

## Available packages

PyCommander is published as a small family of PyPI packages. End users should install `silabs-pycommander`; the rest are building blocks.

| Package | Purpose |
| --- | --- |
| **`silabs-pycommander`** | Recommended end-user package. Provides the `pycommander` command and Python API; depends on CLI and core. The `[gui]` extra adds the GUI executable. |
| **`silabs-pycommander-cli`** | CLI executable and Python API backend. Depends on `pycommander-core`; run the executable with `python -m pycommander_cli`. |
| **`silabs-pycommander-gui`** | GUI executable only. Depends on `pycommander-core`; run it with `python -m pycommander_gui`. Compatibility API imports are deprecated and require the CLI package. |
| **`silabs-pycommander-core`** | The core Python framework that talks to Simplicity Commander. Not functional on its own — it does **not** contain the Commander executable. Always a dependency of one of the packages above. |

See [[Architecture-and-Packages]] for how these relate.

## Choosing between CLI and GUI

The CLI and GUI executables can coexist on the same system. A few rules of thumb:

- Import the Python API from `pycommander`, for example `from pycommander import Commander`. It always uses the CLI executable.
- `pycommander` without arguments, or `pycommander gui`, launches the GUI if and only if the GUI extra is installed; `pycommander gui` explicitly launches it. Other arguments run the CLI.
- To invoke an executable directly, use `python -m pycommander_cli` or `python -m pycommander_gui`. The latter requires the GUI package.
- Imports from `pycommander_gui` remain as deprecated compatibility shims and emit `DeprecationWarning`; use `pycommander` instead. `pycommander_cli` is the backend package, not the preferred import path.

## Coexisting with an existing Simplicity Commander

Installing PyCommander does **not** interfere with any existing standalone installation of Simplicity Commander on your system.

> ⚠️ **Shared configuration.** The CLI and GUI executables share the same `commander.ini` configuration file. For example, if you enable command logging in one executable, it will be enabled for the other. The Python API is independent of the settings stored in this file.

## Verifying the installation

```bash
pycommander --version
```

This prints the PyCommander package version alongside the underlying Simplicity Commander version information. From Python:

```python
from pycommander import Commander

print(Commander().getVersion())
```

See [[Getting-Started]] for your first real commands.
