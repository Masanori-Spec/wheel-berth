# WheelBerth 1.0

[配布ZIPをダウンロード](./WheelBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Check Python wheel payload routes before combining installation libraries.**

A wheel can have correct RECORD sizes/hashes for every archive member yet
contain two paths that spread to the same installed file. A merged
purelib/platlib deployment can also bring otherwise distinct files into
one destination. A batch can produce multiple distribution owners of a
path even if their bytes are equal. Per-wheel checksums alone cannot
identify these destination conflicts.

WheelBerth is a free local read-only CLI. Given local wheels and a specified
library layout, it verifies supported RECORD inventories, projects
root and .data/purelib/platlib members to logical destinations, and reports
exact, case-fold and file/directory collisions. Only a RECORD-consistent,
conflict-free selected projection produces a unique route manifest.
**The app does not install or run wheel payloads.**

## Quick start

Python 3.10+ standard library. Extract and run:

```sh
python wheel_berth.py examples/jobs/collision/manifest.json collision-review
python wheel_berth.py examples/jobs/split/manifest.json split-review
python wheel_berth.py examples/jobs/coownership/manifest.json coownership-review
python wheel_berth.py examples/jobs/clear/manifest.json clear-review
python wheel_berth.py examples/jobs/record_mismatch/manifest.json mismatch-review
```

Use a new output directory each time. Exit 0 = selected projection clear
for this manifest and supported scope; exit 1 = hold due RECORD missing/
wrong value or route conflict (receipt only); exit 2 = malformed/unsupported
input, stale source or I/O error. On write failure a partial directory
can remain; require exit 0 and complete receipt/route manifest. No
installation, compatibility, authenticity or safe-execution guarantee.

## Synthetic examples

| Example | What is checked |
|---|---|
| collision | valid RECORD; root demo/item.txt and .data/purelib/demo/item.txt same destination; both layouts held |
| split | root platlib and spread purelib collide only when libraries merge; selected split layout clear |
| coownership | separate wheels own logical path with identical bytes; hold due ambiguous ownership |
| clear | distinct paths, valid RECORD; route manifest |
| record_mismatch | unique routes but incorrect digest; hold |

In an actual isolated pip 26.3 test, an inert collision wheel installed
successfully using --target with no index/dependencies/compile. The
spread data replaced root data; installed RECORD contained two rows
with the same path and different hashes/sizes, with one mismatch to
resulting file. This is fixture evidence, not a prediction of which
payload every installer would choose. A preflight hold applies regardless
of overwrite order or equal-byte coincidence.

## Your own manifest

Place trusted closed local wheels beside a manifest or in relative subfolders:

```json
{
  "version": 1,
  "layout": "merged",
  "wheels": ["demo_first-1.0-py3-none-any.whl",
             "packages/demo_second-1.0-py3-none-any.whl"]
}
```

Choose layout explicitly:
- merged: root/purelib/platlib ultimately go into one logical lib/ slot
  (including the measured pip --target example).
- split: distinct logical purelib/ and platlib/ slots. Use only if actual
  physical destinations are separate and do not alias through symlinks
  or platform layout. No actual split-system installation tested here.

The receipt includes wheel SHA-256, metadata root scheme, archive member,
RECORD omissions/mismatches and actual size/hash; all routes in BOTH
layouts; exact destination groups and byte-equality evidence; case-fold
and file/directory prefix conflicts; decision for selected model.
Only a consistent selected projection emits route-manifest.json.

The route manifest lists archive payload hashes and logical slots,
not install instructions. RECORD itself is rewritten by installers;
generated installation metadata, bytecode, wrappers and overwrite order
are outside scope. Fix the producer's packaging or deployment design
deliberately and audit again; the tool does not delete/repair colliding
files or claim the wheel is safe to run.

## Primary sources and distinction

- [PyPA Wheel binary distribution format](https://packaging.python.org/en/latest/specifications/binary-distribution-format/)
  defines WHEEL Root-Is-Purelib, .data scheme spreading and RECORD
  hashes including the self-row exception; both purelib/platlib categories.
- [pip wheel installation implementation](https://github.com/pypa/pip/blob/main/src/pip/_internal/operations/install/wheel.py)
  maps archive root/.data paths into the installation scheme and its
  comments explicitly acknowledge overlapping destinations.
- [pip install documentation](https://pip.pypa.io/en/stable/cli/pip_install/)
  documents --target, no-deps and installation options.

Wheel/ZIP tools already inspect archives or install packages. The added
workflow is **original inventory verification, two explicit library maps,
whole-batch route/ownership conflict evidence and conditional route manifest**
without installation. NameQuay addresses ZIP filename representation;
TarTether addresses TAR duplicate-generation restoration; neither
projects Python Wheel scheme routes. No new format, security mechanism,
global novelty or patentability claim.

## Conservative supported profile

- 1–8 distinct distributions, normalized simple lowercase
  distribution-version-py3-none-any.whl (numeric dot versions, no build
  or platform tags). Wheel-Version 1.0, Root-Is-Purelib true/false,
  Tag py3-none-any each exactly once, matching Name/Version.
  Multiple versions of same distribution refused.
- Standard ZIP regular files, simple ASCII relative paths, ≤12 components,
  220 chars/path, 100/component. No explicit directory entries, traversal,
  encryption, nonregular UNIX members, duplicate exact ZIP names, foreign
  .dist-info/.data, spreading into reserved metadata top-level. Store/deflate.
- Root plus .data/purelib and .data/platlib only. No data/scripts/headers,
  entry_points, .pth, RECORD signatures or generated installer metadata
  (INSTALLER, REQUESTED, direct_url.json). No parsing/execution of code,
  dependency resolution, platform compatibility or existing target data.
- RECORD strict UTF-8 CSV 3 columns, one row per member; canonical
  unpadded URL-safe base64 sha256/sha384/sha512 and decimal size;
  RECORD self row blank. Missing/orphan rows, missing/wrong hash or
  size → hold; malformed/duplicate records → error.
- 32 MiB per wheel, 64 MiB total archive, 128 MiB total expanded,
  4,096 members/wheel, RECORD 8 MiB/8,192 rows, manifest 64 KiB,
  report/route cap 32 MiB. Source hash rechecked.
- Conservative casefold/prefix checks, not full Windows/Unicode/FS
  emulation. Existing destination files, imports, dependencies, bytecode,
  script generation, signatures, secret detection, code safety and target
  compatibility not certified. Correct hashes do not prove origin;
  do not install untrusted wheels. Reports contain local names/hashes.
  Production deployment, other environments and commercial demand untested.

## Verify

```sh
python tests/verify.py
python tests/native_pip.py
python examples/make.py NEW_FOLDER
```

Independent fixture-side route map and pairwise collision oracle, actual
CLI subprocesses and invalid RECORD cases. For faster repeat set
WHEELBERTH_IN_PROCESS=1 (same public entry arguments; default subprocess).
Native test uses installed pip to consume only self-generated, executable-
free **text data-only** wheels in new disposable targets, no index,
dependency, cache or bytecode compile. It never imports wheel payloads
or installs into the real Python environment. The application itself
never invokes pip. Results verification/. MIT License.
