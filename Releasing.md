# Releasing

PyCommander is published to PyPI as five wheels (the meta-package plus the CLI/GUI/core packages), built per platform because each flavor wheel embeds a platform-specific Simplicity Commander executable. Releases are driven by the **`build-wheels-and-publish.yml`** GitHub Actions workflow.

## Trigger

The workflow runs on a pushed tag matching `v*.*.*`:

```bash
git tag v0.1.15
git push origin v0.1.15
```

## What the workflow does

For each target platform (`linux-x86_64`, `linux-aarch64`, `linux-aarch32`, `macos-arm64`, `windows-x86`):

1. **Pick Commander executables.** Copies the matching CLI and GUI archives from `archives/` into:
   - `packages/pycommander-cli/src/pycommander_cli/_archive/`
   - `packages/pycommander-gui/src/pycommander_gui/_archive/`
2. **Build wheels.** Runs `hatch build -t wheel` for each package under `packages/*`.
3. **Retag** the wheels so PyPI accepts the platform tags (e.g. `manylinux2014_*`, `macosx_10_9_universal2`, `win_*`). The aarch32 wheel is built on aarch64 and retagged to `manylinux2014_armv7l`.

Then a final job:

4. **Publishes to PyPI** with `twine`, using the `pypi` environment and the `PYPI_API_TOKEN` secret.
5. **Cleans up** the build artifacts.

## Why platform-specific wheels?

Although the Python code is pure Python, the flavor wheels bundle a native Commander executable. Each flavor's `build_hook.py` marks the wheel as **not** pure-Python and lets hatchling infer the correct platform tag:

```python
class PyCommanderBuildHook(BuildHookInterface):
    def initialize(self, version, build_system):
        build_system["infer_tag"] = True
        build_system["pure_python"] = False
```

This ensures `pip` installs the wheel whose embedded Commander matches the user's OS and architecture.

## Versioning

All packages share a single version number (currently **0.1.14**), declared in each `pyproject.toml` and in `pycommander_core/_version.py`. The meta-package pins the exact matching versions of its dependencies:

```toml
dependencies = [
  "silabs-pycommander-core==0.1.14",
  "silabs-pycommander-cli==0.1.14",
]
[project.optional-dependencies]
gui = ["silabs-pycommander-gui==0.1.14"]
```

When cutting a release, bump the version consistently across:

- `packages/pycommander/pyproject.toml` (and its pinned dependency versions + `gui` extra)
- `packages/pycommander-cli/pyproject.toml`
- `packages/pycommander-gui/pyproject.toml`
- `packages/pycommander-core/pyproject.toml`
- `packages/pycommander-core/src/pycommander_core/_version.py`

The `_version.py` value is what `pycommander --version` reports.

## Updating the bundled Commander version

To ship a newer Simplicity Commander, refresh the archives before tagging a release:

```bash
./scripts/update_commander_archives.py            # latest, into archives/
# or
./scripts/update_commander_archives.py --version 1.2.3
```

The release workflow then bundles whatever is in `archives/`. Because the runtime cache directory is keyed by a hash of the bundled archive (see [[Architecture-and-Packages]]), end users automatically re-extract the new executable on first use after upgrading.
