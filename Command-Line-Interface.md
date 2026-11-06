# Command-Line Interface

From the terminal, `pycommander` runs the Simplicity Commander CLI executable for CLI commands and forwards the arguments. If the optional GUI package is installed, no arguments or the `gui` argument will launch the GUI application.

```bash
pycommander --help
pycommander --version
pycommander <command> [options]
pycommander <command> <subcommand> [options]
```

Because it is a drop-in replacement, anything in the [official Simplicity Commander documentation](https://docs.silabs.com/simplicity-commander/latest/simplicity-commander-start/) applies directly.

## Examples

```bash
# Print version (PyCommander + Commander)
pycommander --version

# Show information about a connected device
pycommander device info --device EFR32MG24 --serialno 440055955

# Flash a hex image
pycommander flash firmware.hex --device EFR32FG28 --serialno 440055956
```

## Selecting an executable

The recommended package installs the `pycommander` command. CLI arguments run the CLI executable; with the `[gui]` extra installed, `pycommander` with no arguments or `pycommander gui` launches the GUI.

To invoke either executable directly, bypassing that selection:

Run either executable as a Python module to bypass the `pycommander` command's dispatch:

```bash
python -m pycommander_cli <command> [options]
python -m pycommander_gui <command> [options]
```

## Launching the graphical Simplicity Commander

If you installed the GUI extra (`pip install "silabs-pycommander[gui]"`), you can launch the graphical application with:

```bash
pycommander
pycommander gui
```

Alternatively, run `python -m pycommander_gui`. The GUI package is for launching the application only; install `silabs-pycommander` to get access to the Python API.

## Behavior details

- **Exit codes** are passed straight through from the underlying Commander process, so scripts can rely on them.
- **Ctrl-C** is handled gracefully; interrupting the command returns exit code `130` (`128 + SIGINT`).
- **`--version` augmentation** is the *only* behavioral difference from the bare Commander CLI. Every other argument is forwarded verbatim.

## When to use the CLI vs. the Python API

- Use the **CLI** for one-off commands, shell scripts, and parity with existing Commander-based tooling.
- Use the **[Python API](Python-API-Overview)** when you want typed return values, structured error handling, [[energy streaming|AEM-and-Energy-Measurement]], [[console capture|Console-Streams]], or to orchestrate multi-step flows across one or more kits.
