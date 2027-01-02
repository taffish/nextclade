# Nextclade

Nextclade reports sequence alignments, quality checks and clade assignments.

Nextclade is developed by the [Nextclade project](https://clades.nextstrain.org). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `nextclade` · `3.31.0-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/nextclade/3.31.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/nextclade) and [GHCR](https://github.com/taffish/nextclade/pkgs/container/nextclade).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Web Interface](#web-interface) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**Nextclade 3.31.0** defaults to `nextclade`. The name `nextalign` links to the same launcher. Separate commands provide the browser service `nextclade-web` and the resource helper `nextclade-datasets`. Select them by name after the launcher. Version-specific datasets are separate downloads.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install nextclade 3.31.0-r1
```

## Quick Start

Check the dataset commands distributed with this release.

```sh
taf-nextclade-v3.31.0-r1 nextclade dataset --help
```

Read the native usage text in the terminal. The launcher has a separate help page.

## Usage

### CLI Usage and Command Mode

Show upstream identity and help:

```sh
taf-nextclade -- --version
taf-nextclade -- --help
taf-nextclade nextclade run --help
```

TAFFISH automatic command mode interprets a non-option first argument as a
packaged executable. Use `taf-nextclade nextclade run ...`, not
`taf-nextclade run ...`. Use `--` for option-leading input to the default
`nextclade` command.

Run with a preserved local dataset:

```sh
taf-nextclade nextclade run \
  --input-dataset dataset \
  --output-all results \
  sequences.fasta
```

Or supply explicit references:

```sh
taf-nextclade nextclade run \
  --input-ref reference.fasta \
  --input-annotation annotation.gff3 \
  --output-tsv results.tsv \
  sequences.fasta
```

The latter can omit annotation, tree, or pathogen JSON, but that narrows the
scientific result: amino-acid results, dataset-specific QC/clades, and
phylogenetic placement may be unavailable.

<details>
<summary>Reusable Dataset Contract</summary>

Nextclade datasets form an evolving selectable family; the whole catalog is
not one stable scientific resource. The smallest reusable unit used here is an
explicit dataset ID at an immutable dataset tag. `nextclade-datasets` never
chooses a pathogen, resolves “latest”, or downloads the complete family.
The moving `latest` and `unreleased` selectors are rejected locally.

Prepare one member in the standard personal root:

```sh
base=${XDG_DATA_HOME:-$HOME/.local/share}/taffish/datasets/nextclade
mkdir -p "$base"
TAFFISH_NEXTCLADE_DATASET_INSTALL_ROOT="$base" \
  taf-nextclade nextclade-datasets install \
    --name DATASET_ID --tag DATASET_TAG
```

The existing host directory is mounted read-write at `/dataset-install`; the
helper refuses a marker-only or image-root install target. It resolves the
exact member, performs bounded fresh-staging retries without byte-range resume,
verifies required metadata and the requested tag, rejects links and special
files, records a per-file SHA256 inventory, and promotes the member atomically
under:

```text
${XDG_DATA_HOME:-$HOME/.local/share}/taffish/datasets/nextclade/
  3.31.0/members/<dataset-id>/<dataset-tag>/
```

Under its lock, the installer verifies the entire root it sees through the
mount, using the same version, manifest, inventory and member-integrity checks as
`verify` and mounted CLI use. Unindexed members, stray payload files and symlinks
inside the member tree are rejected. An empty root may be initialized; an
invalid nonempty root is never silently relabelled or reindexed, including when
adding a new member or using `--force`. Preserve an invalid root and restore its
exact known-good contents, or install selected members into a fresh root.
`--force` replaces a member only in a fully verified root; it is not a repair
override for a damaged library.

Interrupted or incomplete members are not advertised as ready. A root manifest
and TSV inventory describe every complete member; `--force` uses a rollback
backup while replacing an existing member. Inspect or validate the prepared
root with:

```sh
taf-nextclade nextclade-datasets list-installed
taf-nextclade nextclade-datasets verify
taf-nextclade nextclade-datasets path --name DATASET_ID --tag DATASET_TAG
```

If an installation is interrupted by Ctrl-C/INT or TERM, wait for it to exit
before inspecting or retrying. A signal handled before cleanup returns 130 or
143. Before the verified commit point, the helper restores the previous member
and root metadata; after that point, the verified replacement is retained.
Cleanup runs once and ignores INT/TERM/HUP, so a signal arriving during cleanup
of an already committed installation can still leave a successful exit 0.
Other installed members are not replaced. Lock cleanup is armed before lock
acquisition; INT/TERM/HUP are deferred only across the acquisition/ownership
handoff. A handled signal in that earliest window removes this install's lock,
but never another writer's lock. Empty initialization directories may remain.
Before retrying, confirm that the host and container see the same root.
Verify the root, then repeat the same install command (including `--force` if
replacement is intended). A successful repeated install without `--force`
leaves complete members unchanged.

Each transaction exclusively creates a private `0700` lock directory and keeps
its staging, index temporaries and replacement backup inside that directory.
Cleanup checks the lock's device/inode identity and refuses a replaced directory
or symlink. Legacy `.staging.*`, `.backup.*` and nonempty `.taffish` paths are
not owned by a new install: installation fails and preserves them for inspection.
Live and dangling control-directory symlinks are rejected, never followed for
cleanup. Do not delete old recovery paths merely because their PID matches a
new container process.

If cleanup itself fails because of storage or permissions, the helper exits 74
and preserves the transaction lock and available recovery files. Do not blindly
delete `.taffish-install.lock` or `.backup.*`. Stop all writers, preserve a copy
of the whole root, and have its owner inspect the exact transaction: an existing
`.taffish-install.lock/backup` is the old member; the lock contains its previous root
manifest/inventory/ready markers. After resolving the underlying error, restore
that exact member to its original ID/tag path and the saved root markers, then
verify the whole root before removing only that inspected transaction's lock
(including its `staging` and `index` children). Legacy recovery paths remain
separate and must not be removed by a newer transaction.
Do not overwrite an uninspected member. Alternatively preserve the failed root
and install the selected exact members into a fresh version root from known
sources. A stale lock is intentionally not removed automatically.

**Mac Podman can report success while the new host root is empty.** If you
rename a complete `3.31.0` directory and immediately create an empty one
with the same name, the container may still see the moved root. For the same
ID and tag, `nextclade-datasets install` can print `already complete` and
exit 0 without writing to the new host directory. This happened both with
the wrapper and with the helper called directly in the image. A shell in
the container also read the old marker through the mount. The Docker
control saw the new marker and wrote to the new directory. The helper
checks the mounted view. This was independent of the upstream Nextclade CLI.

Do not use `--force` to resolve this mismatch. In one check it exited 74,
left the requested directory empty and created an empty
`.taffish-install.lock` in the moved root. The old member files remained
intact in that check. A separate retry exited 64 when the helper still saw
an old `.staging.*` recovery path. An explicit `verify` of an empty host
root also exited 64, this time at the wrapper's host check.

1. Stop writers and preserve both roots, including all locks and recovery
   files. Use a previously unused, writable directory for
   `TAFFISH_NEXTCLADE_DATASET_INSTALL_ROOT` and repeat the install there.
   If you must reuse the name, **before recreating it** check inside a
   container with the same parent mounted at `/dataset-install`. Confirm
   the moved root's `TAFFISH_DATASET_READY` is visible at its new location
   and `/dataset-install/3.31.0` is absent. A fixed delay cannot establish
   this. If either check fails, use a different path.
2. On the host, inspect the new `3.31.0` directory under the chosen parent.
   Check `TAFFISH_DATASET_MANIFEST.json`, `TAFFISH_DATASET_INVENTORY.tsv`
   and `TAFFISH_DATASET_READY`. Match the requested ID and tag to the
   inventory and check the actual files under `members/<id>/<tag>/`.
3. Leave `TAFFISH_NEXTCLADE_DATASET_INSTALL_ROOT` unset, keep
   `TAFFISH_NEXTCLADE_DATASET_AUTO_MOUNT=1` and set
   `TAFFISH_NEXTCLADE_DATASET_PATH` to the absolute path of that specific
   `3.31.0` directory. Run `taf-nextclade nextclade-datasets verify` with
   those settings. Use the root only if both the host checks and verification
   succeed. Keep the explicit path for later commands on a nonstandard root.

SIGKILL, machine failure, and power loss cannot run shell cleanup. The same
preserve-and-inspect recovery boundary applies; this helper is not a durable
database journal. It does not promise atomicity against arbitrary disk failure
or uninterrupted readers during a multi-file root-index update.

The standard personal root, `/usr/local/share/taffish/datasets/nextclade/3.31.0`,
and `/opt/taffish/datasets/nextclade/3.31.0` are discovered in that order and
mounted read-only at `/opt/taffish/datasets/nextclade`. Set
`TAFFISH_NEXTCLADE_DATASET_PATH` to select another complete version root, or
`TAFFISH_NEXTCLADE_DATASET_AUTO_MOUNT=0` to disable discovery. The explicit
path is fail-closed: an empty, incomplete, or unsafe root stops before container
command execution. Prepared-root paths must not contain whitespace, commas,
colons, or glob characters; symlinks are resolved to a physical path before
validation. The thin container-side launcher quietly recomputes complete
member inventories and cross-checks member identity, root manifest, root TSV and
ready markers before every `nextclade` or `nextalign` invocation that can consume
an automatically mounted root. It then `exec`s the original pinned binary without
changing argv, help, exit/signal behavior, or machine-readable stdout. Pass the
container path printed by `nextclade-datasets path` to
`nextclade run --input-dataset`.

An exact older tag remains valid when the catalog has a newer default tag.
The helper checks membership in `versions`, passes your exact tag to the
upstream downloader, and verifies the downloaded `pathogen.json` tag. It does
not silently substitute the catalog's `version` (latest) field.

Prepared members must contain a readable, nonempty reference named in `pathogen.json` (`files.reference`), plus each declared `files.treeJson` or `files.genomeAnnotation`. Safe relative subdirectories and custom reference filenames are supported. A missing declared analysis input is rejected before install or reuse; optional README/examples are not prerequisites for running the CLI. Preserve an invalid library and repair from a trusted source, rather than editing its version or integrity markers. This check is not scientific validation of file contents.

Prepared roots are app-version scoped. A 3.30.0 prepared root is not silently
relabelled as 3.31.0: keep it for the older wrapper, or prepare the same exact
upstream ID/tag into the new version root. Explicit upstream `--input-dataset`
remains available for independently preserved ordinary dataset directories.

Automatic mounting is preferred because the app supplies both the read-only
bind and the integrity marker. If site policy requires manual runtime binds,
disable discovery and preserve the same preflight explicitly:

```sh
TAFFISH_NEXTCLADE_DATASET_AUTO_MOUNT=0 \
TAFFISH_DOCKER_RUN_ARGS="-v /host/root/3.31.0:/opt/taffish/datasets/nextclade:ro -e TAFFISH_NEXTCLADE_DATASET_MOUNTED=1" \
TAFFISH_CONTAINER_BACKEND=docker taf-nextclade nextclade-datasets verify

TAFFISH_NEXTCLADE_DATASET_AUTO_MOUNT=0 \
TAFFISH_PODMAN_RUN_ARGS="-v /host/root/3.31.0:/opt/taffish/datasets/nextclade:ro -e TAFFISH_NEXTCLADE_DATASET_MOUNTED=1" \
TAFFISH_CONTAINER_BACKEND=podman taf-nextclade nextclade-datasets verify

TAFFISH_NEXTCLADE_DATASET_AUTO_MOUNT=0 \
TAFFISH_APPTAINER_RUN_ARGS="--bind /host/root/3.31.0:/opt/taffish/datasets/nextclade:ro --env TAFFISH_NEXTCLADE_DATASET_MOUNTED=1" \
TAFFISH_CONTAINER_BACKEND=apptainer taf-nextclade nextclade-datasets verify
```

Omitting the marker bypasses automatic preflight and is unsupported. The three
forms above expose the same container path; replace the final `verify` command
with the intended Nextclade invocation only after it succeeds.

For site installation, an administrator creates a dedicated writable parent
at `/usr/local/share/taffish/datasets/nextclade`, runs the same exact-member
install with `TAFFISH_NEXTCLADE_DATASET_INSTALL_ROOT` pointing there, verifies
the root, and leaves directories mode 0755 and files mode 0644. Ordinary users
then discover and reuse it read-only without write permission. Do not combine
personal and site writers, and do not modify a prepared member in place.

In an administrator shell with TAFFISH and the selected container backend
available, replace the two selectors with the exact approved member:

```sh
site=/usr/local/share/taffish/datasets/nextclade
install -d -m 0755 "$site"
TAFFISH_NEXTCLADE_DATASET_INSTALL_ROOT="$site" \
  taf-nextclade nextclade-datasets install --name DATASET_ID --tag DATASET_TAG
TAFFISH_NEXTCLADE_DATASET_PATH="$site/3.31.0" \
  taf-nextclade nextclade-datasets verify
```

The helper supplies 0755/0644 modes; do not recursively change permissions on
an existing shared library. An ordinary user can then verify and locate that
same member without downloading it again:

```sh
TAFFISH_NEXTCLADE_DATASET_PATH=/usr/local/share/taffish/datasets/nextclade/3.31.0 \
  taf-nextclade nextclade-datasets verify
TAFFISH_NEXTCLADE_DATASET_PATH=/usr/local/share/taffish/datasets/nextclade/3.31.0 \
  taf-nextclade nextclade-datasets path --name DATASET_ID --tag DATASET_TAG
```

These explicit overrides avoid a personal root shadowing the site root.
For an `/opt` site, use `/opt/taffish/datasets/nextclade` in the same commands.

Important resource limits:

- upstream dataset tags are fixed selectors, but the catalog evolves;
- the upstream catalog/repository does not publish a uniform resource license,
  member byte size, or authoritative checksum;
- run `--dry-run` before installation to inspect host `available_bytes` and
  reserve space conservatively because the member size is unavailable;
- installation fails before creating a lock or moving an old member if the
  filesystem cannot be measured or has less than the minimum free-space bound.
  Local sources require twice their measured bytes plus 1 MiB; unknown remote
  sizes have only a 1 MiB metadata floor, not a complete capacity guarantee;
- failed network attempts restart into fresh staging rather than resuming a
  partial transfer; a completed prepared root or `--source-dir` is the reuse path;
- `--dry-run` reports size/checksum as unavailable, and the recorded
  SHA256 values are post-download local integrity evidence, not upstream
  authenticity evidence;
- review the selected dataset's provenance and terms before installing or
  sharing it at site scope;
- preparation requires network unless `--source-dir` supplies an already
  acquired exact member; verify, lookup, and local analysis can be offline.

</details>

### TAFFISH help

```sh
taf-nextclade-v3.31.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/nextclade/3.31.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Web Interface

### Browser Interface

On the main page, select the version under the title for build details.
The main page and About page now scroll to reveal their footers.
Even with a local catalog the About page can request contributor avatars
from GitHub. For local-only use, block external browser requests. The
portraits may be unavailable offline. Keep user inputs and results private.

Docker:

```sh
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8765:8000" \
  TAFFISH_CONTAINER_BACKEND=docker \
  taf-nextclade nextclade-web --port 8000 --host-port 8765
```

Podman uses the equivalent Podman runtime option:

```sh
TAFFISH_PODMAN_RUN_ARGS="-p 127.0.0.1:8765:8000" \
  TAFFISH_CONTAINER_BACKEND=podman \
  taf-nextclade nextclade-web --port 8000 --host-port 8765
```

Apptainer shares the host network:

```sh
TAFFISH_CONTAINER_BACKEND=apptainer \
  taf-nextclade nextclade-web --port 8765 --host-port 8765
```

The helper prints starting status, URL, SSH tunnel, Ctrl-C instruction, and log
path before a blocking child starts, then prints ready only after the owned
Nginx process belongs to this session and its readiness endpoint returns this
session's unique identity. A pre-existing service on the same port cannot make
a failed second session report ready. It supervises that
process continuously; a critical exit names the component, shows a log tail,
cleans up, and exits nonzero. Ctrl-C and TERM use bounded process-group cleanup
with statuses 130 and 143. During that cleanup, further INT/TERM/HUP signals are
ignored so they cannot interrupt the final process cleanup and stopped marker.
Closing the output pipe does not bypass cleanup or change a handled signal's
status. If cleanup fails, the helper reports `cleanup incomplete`, retains
available diagnostics and attempts to exit 74. An outer signal status alone
cannot confirm cleanup. Check the stop message, port and diagnostics before
restarting.
If the runtime directory's identity changes, it is not removed or followed;
already recorded owned processes are still stopped and the helper fails with 74.
An early-interrupt cleanup recovers the owned PID/group from the private
handshake before waiting, including the launch-to-registration window.
For a remote host, keep the published port on
127.0.0.1 and use the printed SSH tunnel. Apptainer shares the host network, so
the selected port must also satisfy site policy and firewall rules. Browser
uploads and displayed/exported results may reveal filenames, sequence or sample
identifiers, and analysis results; use a trusted browser session and never expose
this unauthenticated service beyond loopback.

For the commands above on a remote host, open a separate local terminal:

```sh
ssh -N -L 8765:127.0.0.1:8765 user@server
```

Then open `http://127.0.0.1:8765/` locally. Stop the service in its original
terminal with Ctrl-C, and stop the SSH tunnel separately when finished.

The Web client normally contacts the official data server for discovery and
download, while computation occurs in the browser. Bundled Web assets alone do
not make dataset discovery offline. For disconnected use, preserve the selected
dataset and catalog and use upstream Web URL parameters, such as
`dataset-server` pointing to a user-managed loopback HTTP server, together with
an exact `dataset-name` and `dataset-tag`. The image does not start that separate
dataset server. This local-catalog path was tested with a synthetic fixture;
the CLI read-only mount is not automatically injected into browser state.

For a persistent HTTP log, set `TAFFISH_NEXTCLADE_WEB_LOG_FILE` before any of
the backend commands above, using a path inside the wrapper-bound working
directory or home:

```sh
export TAFFISH_NEXTCLADE_WEB_LOG_FILE="$PWD/web session.log"
```

The app forwards this value without joining command arguments. A nonempty value
selects the log; an explicit `nextclade-web --log-file FILE` overrides it.
Use a fresh log path because the service truncates the selected file on
startup. Unset or empty values retain the disposable per-session log. This interface
preserves whitespace paths across Docker, Podman, and Apptainer; it does not
change unrelated host mounts or make an image-root path writable.

Current TAFFISH automatic command mode reconstructs a shell command line, so
ordinary shell quotes alone do not preserve CLI argument boundaries. For other
CLI input/output paths containing spaces, pass literal quotes, for example
`'"input file.fasta"'` as one argument. Avoid shell metacharacters in such paths;
the Web log environment-variable interface above is preferred for service logs.
The image includes Bash for the generated complex-command shell path; adding
Bash to the host would not supply this container dependency.

#### Local source-checkout service testing

Installed users should use the `taf-nextclade` commands above. In a source
checkout, use the generated wrapper for long-running services. In a Docker
test with TAFFISH 0.13.0, `taf run` answered HTTP requests while its captured
startup and readiness messages appeared only on exit. Use the generated
wrapper for live prompts and foreground Ctrl-C.

For local testing, build the generated wrapper and run it directly:

```sh
taf build
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8765:8000" \
  TAFFISH_CONTAINER_BACKEND=docker \
  target/taf-nextclade-v3.31.0-r1 \
  nextclade-web --port 8000 --host-port 8765
```

Use Ctrl-C in the attached foreground terminal to stop the service. Wait for
the wrapper to exit before reusing its port. Sending TERM only to the outer
shell or the Apptainer parent is not a supported service-manager interface.

## Inputs and Outputs

Inputs include FASTA (including gzip, bzip2, xz, or zstd compression), a local
dataset directory/zip, reference FASTA, optional GFF3 annotation, optional
Auspice tree JSON, and optional pathogen JSON.

`--output-all DIR` writes the standard aligned FASTA, CSV/TSV, JSON,
translation, annotation, and tree outputs. Individual `--output-*` options
select exact paths. Treat output schemas and biological interpretation as
upstream contracts tied to both the pinned program and selected dataset.

Use a new file path for `nextclade dataset get --output-zip` and keep the
original archive. After the catalog index loads, the native CLI can truncate
an existing file before the archive request completes. An HTTP 404 for the
archive can leave that file empty. Check for exit code 0 and verify ZIP
integrity before using the download or replacing the original.

Version 3.31.0 accepts UTF-8 byte-order marks at the beginning of CLI input
files and skips comment lines starting with `#` or `;`. Check record counts
when comparing with older releases. Empty names are retained in result tables.
Tree and annotation exports use `unnamed-<index>` for these records, where the
index starts at zero. Preserve the original files and use fresh output paths.

Check the exit status before using any outputs. In a test with invalid UTF-8
on line 2, `nextclade run --output-all` exited 1, named the file and line, and
left header-only CSV and TSV files plus empty NDJSON and aligned FASTA files.
The main JSON and tree files were absent. Discard the failed output set and
retry with valid UTF-8 in a new directory.

Even successful runs may emit records in different orders. Check counts and
match records by `index` across JSON, NDJSON, CSV and TSV. Use
`nextclade run --in-order` to keep successful records in input order.
Check errors separately.

Version 3.30.0 introduced `qc.<rule>.lengthScaling.factor` columns to CSV/TSV.
Read columns by header name, not fixed numeric position. QC length scaling is
optional in dataset configuration; without `lengthScaling`, existing thresholds
are unchanged. Experimental recombination detection depends on dataset settings
and can be overridden with `--with-recombination` or `--without-recombination`
(these options are mutually exclusive). This experimental interface is excluded
from upstream semantic-versioning guarantees; preserve both program and dataset
identity when comparing outputs. TAFFISH does not enable it implicitly.

## Technical Details

Release: [v3.31.0-r1](https://github.com/taffish/nextclade/tree/v3.31.0-r1) · [Package manifest](https://github.com/taffish/nextclade/blob/56600b53857c3e47a2a1270d2ef2d251ec844d3c/taffish.toml) · Image: `ghcr.io/taffish/nextclade:3.31.0-r1`

<details>
<summary>Package overview</summary>

`nextclade` packages [Nextclade](https://github.com/nextstrain/nextclade) for
TAFFISH. The same image contains the native CLI and official Nextclade Web
client from one pinned upstream commit.

Package identity:

- name: `nextclade`
- command: `taf-nextclade`
- kind: `tool`
- version: `3.31.0-r1`
- TAFFISH app license: Apache-2.0
- upstream license: MIT
- native platforms: `linux/amd64`, `linux/arm64`
- upstream release: [3.31.0](https://github.com/nextstrain/nextclade/releases/tag/3.31.0)
- upstream commit: `7d10f82ac30f6d1501654214f42ea2574a34ad5a`

The [official 3.31.0 release](https://github.com/nextstrain/nextclade/releases/tag/3.31.0) updates input parsing, record labels and the Web layout. The CLI and browser client share one commit. TAFFISH keeps upstream computation unchanged.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install this release from TAFFISH Hub:

```sh
taf update
taf install nextclade 3.31.0-r1
```

To test a local checkout, use the generated target wrapper described below.

</details>

<details>
<summary>What This App Packages</summary>

- `nextclade`: upstream alignment, mutation calling, clade assignment, quality
  control, phylogenetic placement, dataset and utility CLI
- `nextalign`: compatibility symlink to the same CLI binary
- `nextclade-web`: foreground service for the pinned official Web client
- `nextclade-datasets`: exact-member dataset preparation, integrity and reuse
- `nginx`: static server used only by `nextclade-web`
- `nextclade-smoke`: packaging and runtime test helper

The Web assets came from upstream workflow run
[`51072468699`](https://github.com/nextstrain/nextclade/actions/runs/51072468699)
for the pinned commit. Packaging rewrites official-site asset URLs to the local
service, disables Plausible analytics, and removes source maps. It does not
replace the upstream analysis code or visible UI.

The upstream repository and release ship both the native CLI and the official
browser client; no separate package extra, plugin, companion desktop project,
or noVNC layer is needed. The CLI is the primary command-reproducible surface.
The Web client is an optional official browser interface served as static files,
not a native desktop application; native-window and noVNC geometry checks are
therefore N/A.

The app includes small packaging test fixtures, but no production datasets or
user sequences. It does not include a browser, authentication, or TLS, and does
not freeze the changing dataset selected by a network-backed “latest” request.

</details>

<details>
<summary>Backend Capability Matrix</summary>

| Capability | Docker | Podman | Apptainer | Boundary |
| --- | --- | --- | --- | --- |
| CLI and offline checks | OCI image | OCI image | read-only SIF | Tested on native ARM64 and AMD64 with Docker and Podman, and on AMD64 with Apptainer. |
| Prepared dataset install | automatic read-write bind from `TAFFISH_NEXTCLADE_DATASET_INSTALL_ROOT` | same | same | Host directory must already exist and be writable; helper confirms an actual bind for `/dataset-install`. |
| Prepared dataset reuse | automatic read-only bind | automatic read-only bind | automatic read-only bind | Complete personal/site/override version root only. |
| Web service | loopback `-p` mapping | loopback `-p` mapping | shared host network, no `-p` | Foreground helper; no authentication/TLS; keep loopback-only and choose an unused site-allowed port. |

The release notes record the checks for this exact version. Rootless Podman needs a working host-side init binary for `--init`.

</details>

<details>
<summary>Runtime Write Map and Network Boundary</summary>

| Path | Writer | Lifetime | Mount/cleanup contract |
| --- | --- | --- | --- |
| `/tmp/nextclade-web.*` | Web helper/Nginx | one service | unique directory removed on successful cleanup after normal, signal, startup or critical exit |
| `TAFFISH_NEXTCLADE_WEB_LOG_FILE` / explicit `--log-file FILE` | Web helper/Nginx | caller-selected | persistent wrapper-bound output; parent must be writable |
| `/tmp/nextclade-dataset-*` | dataset helper | one command | catalog/log scratch; removed by trap |
| `/dataset-install/3.31.0` | dataset helper | persistent | only an actual explicit writable host bind |
| requested CLI outputs/workdir | Nextclade CLI | persistent | caller's wrapper-bound working directory |
| image root (`/opt`, `/usr`, `/var/lib/nginx`) | nobody at runtime | immutable | no runtime chmod/chown or write dependency |

Network is required for `dataset list|get`, helper network installation,
`run --dataset-name`, parts of `sort`, and normal Web discovery. A run with
preserved local input and dataset is offline-safe. The manifest smoke does not
perform implicit network access.

Upstream maintains paired CLI tags (`3.31.0`) and Web tags (`web-3.31.0`) for
the same stable commit. The watch rule intentionally filters `web-*` and strips
that prefix before version comparison, preventing unrelated mixed-tag lines from
masking future stable updates while tracking the browser surface packaged here.

</details>

<details>
<summary>Packaging, Provenance, and Size</summary>

The Dockerfile uses a digest-pinned Alpine base and upstream native musl
binaries. A thin packaged `nextclade` launcher performs full verification before
any automatically mounted dataset is consumed, including TAFFISH automatic
command mode, while preserving stdout for machine-readable upstream commands.
Web assets and CLI provenance are embedded; build-only `curl`/`file`, the Web
archive, source maps, toolchains, build caches, headers, and sysroots are absent
from the final filesystem. BusyBox `wget` remains for explicit dataset downloads.
Bash, `jq`, Nginx, CA certificates, and small POSIX helpers
are intentional runtime dependencies for generated wrapper commands, dataset
validation and the Web service. The already-executable upstream binary is not
chmod'ed again in the final stage, avoiding a duplicate binary layer without
removing runtime payloads.

Docker reported 53,489,946 bytes on ARM64 and 54,269,581 bytes on AMD64.
The CLI and the bundled Web assets account for most of each image.

</details>

<details>
<summary>Validation and limits</summary>

All 20 manifest tests and the combined 17-command presence check passed
offline on both architectures with Docker and Podman and on AMD64 with
Apptainer. Docker and Podman also passed read-only, nonzero-UID checks.
Generated wrappers on the five combinations exercised local fixtures,
mounted storage, invalid arguments, service readiness, startup and shutdown.
A headless Chrome session on ARM64 Docker checked the version dialog, page
scrolling, filters, tree controls and JSON, TSV and SVG downloads. The other
hosts were tested at the HTTP and service level. Full processing by `sort`
with a remote index was not validated.

These are software-packaging tests, not scientific acceptance of any production
dataset. Full production catalog coverage and administrator installation into
actual shared system directories were not validated. No production dataset is
bundled. A read-only mount for the CLI does not make that directory available to
the browser. Local readiness checks are separate from the publishing Action
and public registry and Index checks.

</details>

## Troubleshooting

- `executable file not found ... run`: use `taf-nextclade nextclade run ...`.
- dataset install refuses `/dataset-install`: set the install-root environment
  variable to an existing writable host directory; a marker alone is rejected.
- selected dataset root is invalid: run `nextclade-datasets verify`, repair or
  replace it, select another root, or explicitly disable auto-mount.
- Web UI has no dataset list: permit access to the official server, or supply
  preserved local resources through the upstream Web URL-parameter interface;
  remote catalog discovery cannot work offline. CLI filesystem binds do not
  automatically supply the browser's dataset state.
- browser cannot connect: wait for ready and match host/container port mapping.
- missing amino-acid, clade, QC, or placement results: use the appropriate
  complete pathogen dataset instead of a bare reference.
- custom Web tree fails in the diversity panel: retain the Auspice
  `meta.genome_annotations.nuc` genome map, even when there are no protein CDSs.
  A minimal tree accepted by the CLI need not contain all Web display metadata.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

TAFFISH packaging is Apache-2.0. Upstream Nextclade is MIT licensed; third-party components in the official Web bundle retain their own terms. Dataset licensing is separate and not declared uniformly by the
upstream catalog.

Cite: Aksamentov I, Roemer C, Hodcroft EB, Neher RA. Nextclade: clade
assignment, mutation calling and quality control for viral genomes. *Journal
of Open Source Software*. 2021;6(67):3773.
[doi:10.21105/joss.03773](https://doi.org/10.21105/joss.03773).

Detailed upstream manual:
[Nextclade documentation](https://docs.nextstrain.org/projects/nextclade/en/stable/).

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
