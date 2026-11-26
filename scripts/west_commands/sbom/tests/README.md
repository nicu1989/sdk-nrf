# Testing `west ncs-sbom`

The suite checks whether an SBOM describes the files that went into an NCS build, which
repositories supplied them, which licenses apply and how the packages depend on each other.
It exercises the installed west extension in a real workspace. The 28 pytest cases comprise
24 feature and workspace cases and four firmware builds. All four builds run without hardware.

## Run locally

Use a shell with the NCS toolchain for the revision under test active. The commands below work
in PowerShell, Bash and zsh. Use Python 3.12 and the `west` executable from the same Python
environment. On Windows, put the workspace and toolchain on the same drive so the SBOM command
can calculate relative paths.

### Existing base SDK workspace

Start in the `nrf` repository. The tests read projects at the revisions specified by its
`west.yml`. In a fresh test workspace, `west update` populates them. If your development
workspace intentionally uses other module revisions, use a separate workspace for testing.

```sh
west topdir
west update
python -m pip install -r scripts/west_commands/sbom/tests/requirements.txt
python -m pytest -ra scripts/west_commands/sbom/tests -m "not matter"
```

The last command runs all 24 feature and workspace cases plus MPSL, MCUboot and TF-M.
For a shorter feedback cycle, choose a command from this table. Run each from `nrf`.

| What to run | Command |
| --- | --- |
| List every case and its pytest ID | `python -m pytest --collect-only -q scripts/west_commands/sbom/tests` |
| Feature and workspace tests, with no firmware compilation | `python -m pytest -ra scripts/west_commands/sbom/tests -m "not sdk_build"` |
| Just the license, cache, input and metadata cases | `python -m pytest -ra scripts/west_commands/sbom/tests/test_command.py` |
| One real sample, retaining its build and reports | `python -m pytest -ra "scripts/west_commands/sbom/tests/test_samples.py::test_sample[timeslot]" --sbom-work-dir=../sbom-test-runs` |

Replace `timeslot` in the last command with `mcuboot`, `tfm` or, in a Matter workspace,
`matter`. Quoting the full case ID also works in shells that expand square brackets.

### Full SDK and Matter workspace

Start with a fresh directory containing a checkout named `nrf` that includes these tests and
the SDK revision you want to exercise. Run these commands from the **parent of that checkout**.

```sh
west init -l --mf scripts/west_commands/sbom/tests/west-matter.yml nrf
west update --narrow -o=--depth=1
cd nrf
python -m pip install -r scripts/west_commands/sbom/tests/requirements.txt
python -m pytest -ra scripts/west_commands/sbom/tests
```

Use `-m matter` on the last command to run only the Matter template. The test manifest imports
this checkout's SDK manifest and pins the `ncs-matter` add-on to `v1.0.99-preview-nrf7120`.
It imports the add-on's `matter` project (connectedhomeip) with its declared submodules.
This pin supports the SDK after the removal of Partition Manager. Running all four samples in
this workspace also exercises the base SDK configuration. Each base sample uses a private copy
of the west config that points its subprocesses at `west.yml`.

## Implementation and files

Paths in this table are relative to this guide.

| File | Responsibility |
| --- | --- |
| [conftest.py](conftest.py) | Registers the `sdk_build` and `matter` markers and `--sbom-work-dir`. Resolves the west workspace from the checkout, loads the manifest and creates a separate directory for each test. The `case` fixture sets `ZEPHYR_BASE` from the cloned Zephyr project, invokes commands, logs both output streams and checks the exit status. |
| [requirements.txt](requirements.txt) | Includes the command's own ScanCode and SPDX dependencies. Adds pytest, west, YAML parsing, the signing libraries and independent SPDX readers and validators. Install it with the interpreter that supplies west. |
| [sbom_reports.py](sbom_reports.py) | Reads SPDX 2.3 tag-value with `spdx-tools` and SPDX 3.0.1 JSON-LD from its graph. Maps format-specific IDs to package names, versions, owned file paths, SHA-1 hashes and directed dependency edges. It also walks those edges to test whether an application depends on a package transitively. |
| [test_command.py](test_command.py) | Exercises file selection, CLI diagnostics, the six license and provenance detectors, cache compatibility, package metadata and report validation. |
| [test_build_input.py](test_build_input.py) | Supplies small linker maps, archive listings and nested build commands to the extractor. Runs west against synthetic sysbuild directories to exercise HEX fallback and domain selection. |
| [test_workspace.py](test_workspace.py) | Uses Git and the west manifest to select one tracked regular file from each active, cloned project. Submits the entire list to one west invocation and checks the owner, package download location and on-disk checksum for each file. |
| [test_signing.py](test_signing.py) | Generates temporary ECDSA keys, exercises encrypted PEM and cosign key formats and verifies signatures through both the CLI and the Python cryptography library. |
| [test_samples.py](test_samples.py) | Defines the board and CMake arguments for each sample, runs `west build --sysbuild`, generates reports and checks the package and file evidence described below. |
| [west-matter.yml](west-matter.yml) | Defines the test workspace that combines the SDK revision under review with the pinned Matter add-on. |
| [Command README](../README.rst) | Documents the command's options, build analysis and a short local testing walkthrough. |
| [west-sbom.yml](../../../../.github/workflows/west-sbom.yml) | Provisions the native toolchain and runs the base and Matter test selections on each GitHub Actions platform. |
| [scripts-test.yml](../../../../.github/workflows/scripts-test.yml) | Excludes this directory from the general Python scripts job. The dedicated SBOM workflow supplies the west workspace, SDK projects and firmware toolchain. |

## What the tests verify

### Feature and workspace cases

| Cases | Evidence checked |
| --- | --- |
| File selection and errors | Combines recursive globs, exclusions, repeated inputs, directories and a list containing relative paths. Compares the exact output file set and hashes. Six invalid-input cases require a failing exit status and the corresponding diagnostic. |
| License detection | Checks SPDX tags, a full Apache notice from MCUboot, external license rules for a binary, and actual ScanCode output. Exercises optional detector ordering and distinguishes the concluded license from license evidence found inside a file. |
| Cached results | Writes and reads a v2 cache with licenses and copyright, merges cached evidence with fresh detection, reads a legacy cache, invalidates a cached hash after an edit and rejects an unknown schema version. |
| Git and package metadata | Creates a local Git repository to check its origin, revision and local-edit evidence. Uses the SDK's mbed TLS project to check supplier, package URLs, upstream identifiers and download URL overrides. Validates its compact reports with the SPDX 2.3 document validator and `spdx3-validate`. |
| Workspace ownership | Discovers projects from the active manifest, including Zephyr and nrfxlib. File identity includes the owning package, so multiple repositories can each report a file called `./LICENSE`. |
| Build extraction | Tests GNU and LLVM linker-map entries, allowed map-only archives, prebuilt archive members, nested GN and CMake commands, and the direction of a linker dependency. Synthetic sysbuild domains exercise a runner-provided HEX image, empty domains, per-domain output names and an unavailable explicit target. |
| Signing | Signs a tag-value report with an encrypted PEM key and a JSON-LD report with an encrypted cosign key. Checks exported public keys, the bundle digest and signature, rejection of a wrong password or key, tampering, and preservation of an existing report when output paths collide. |

### Firmware cases

The board is `nrf54l15dk/nrf54l15/cpuapp`, with `/ns` appended for TF-M. For each build,
the tests read `domains.yaml` and identify domains with a linker map or a runner-provided HEX
image. Each such domain must produce a nonempty HTML report and matching SPDX 2.3 and 3.0.1
inventories. The tests also check the domain's application package, build date and requested CPE.

| Pytest ID | Sample | Evidence from the actual build |
| --- | --- | --- |
| `timeslot` | `nrf/samples/mpsl/timeslot` | Checks the application source, a Zephyr kernel input and the linked nrfxlib `libmpsl.a` archive against files on disk. Checks the dependency path to nrfxlib and the externally concluded Nordic license for the archive. Also exercises an explicit ELF and map pair. |
| `mcuboot` | `nrf/samples/bluetooth/peripheral_lbs` | Enables `SB_CONFIG_BOOTLOADER_MCUBOOT`. The application and bootloader must each contain their own main source file and exclude the other domain's main source. |
| `tfm` | `nrf/samples/tfm/tfm_hello_world` | Checks the nested TF-M Ninja build and a compiled C source under `secure_fw/` against its trusted-firmware-m package, revision, checksum and dependency path. |
| `matter` | `ncs-matter/samples/template` | Checks the nested GN build, a connectedhomeip messaging source and its package dependency. Checks that the factory-data domain contains the generated `factory_data.hex` with the correct checksum. |

## CI results and failure diagnosis

The **NCS west ncs-sbom** workflow runs on relevant pull requests and supports **Run workflow**
in GitHub Actions. It runs `base` and `matter` separately on `ubuntu-24.04`, `windows-2022` and
`macos-26`. Each job selects the toolchain for the checkout, initializes the corresponding
manifest, updates its projects and runs pytest. A failure in one job leaves the other matrix
jobs running.

Open the artifact named `sbom-<runner>-<suite>` for the failing job. It contains `junit.xml`,
numbered command logs and generated reports. Artifacts are retained for seven days. To keep
the equivalent files locally, including the firmware build directory for further investigation,
run the following command from `nrf`.

```sh
python -m pytest -ra scripts/west_commands/sbom/tests -m "not matter" --sbom-work-dir=../sbom-test-runs --junitxml=../sbom-test-runs/junit.xml
```

Within `sbom-test-runs/sbt-*/`, each case has its own directory. Open `logs/` to see the exact
command, its arguments and combined output. For sample cases, compare the files under
`reports/` with `b/domains.yaml` and the corresponding domain under `b/`. The pytest failure
includes the case ID and the failing command's log path for subprocess errors. Without
`--sbom-work-dir`, pytest uses a temporary run directory that it removes at session teardown.

Two known behaviors have strict expected-failure markers.

| Case | Reproduction and interpretation |
| --- | --- |
| `test_unstaged_change[unstaged]` | Edit a tracked file without staging it and scan it with `git-info`. The current report omits the local-modification comment. The staged-edit case checks the successful counterpart. |
| `test_standalone_hex_without_archiver` | Analyze a standalone HEX-only domain whose CMake cache omits `CMAKE_AR`, as in Matter's factory-data build. The current command reports a CMake cache parsing error. Supplying the toolchain archiver with `--ar` works around it. |

`XFAIL` identifies the matching known failure. Another error fails the test normally.
After a fix, a strict `XPASS` fails CI so the maintainer can remove the marker and keep the
regression test. To see the original assertion locally, add `--runxfail` to the command
for the individual case.
