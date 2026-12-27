nextclade 3.31.0-r1
Purpose: Analyze sequences in the CLI or start the official browser interface.
  Keep external 3.30.0 roots intact. Prepare a separate 3.31.0 root.
Usage:
  taf-nextclade -- --help
  taf-nextclade nextclade dataset --help
Common tasks:
  Analyze with a preserved dataset:
    taf-nextclade nextclade run --input-dataset dataset \
      --output-all results sequences.fasta
  Analyze with explicit references:
    taf-nextclade nextclade run --input-ref reference.fasta \
      --input-annotation annotation.gff3 --output-tsv results.tsv sequences.fasta
Prepare one exact reusable dataset member:
  base=${XDG_DATA_HOME:-$HOME/.local/share}/taffish/datasets/nextclade
  mkdir -p "$base"
  TAFFISH_NEXTCLADE_DATASET_INSTALL_ROOT="$base" \
    taf-nextclade nextclade-datasets install --name DATASET_ID --tag DATASET_TAG
  taf-nextclade nextclade-datasets list-installed
  taf-nextclade nextclade-datasets path --name DATASET_ID --tag DATASET_TAG
  Select an exact ID/tag; --force never bypasses invalid roots or recovery files.
  Use --dry-run first. Missing declared reference, tree or annotation fails.
  Upstream size/checksum/license are not uniformly supplied:
  leave enough space and review dataset terms before installation or sharing.
  After INT/TERM, wait for exit and verify before retrying.
  Mac Podman may still show a renamed 3.31.0 root through the mount. If you
  immediately recreate it empty, nextclade-datasets install for the same ID/tag
  may say "already complete" and exit 0 while the new host root stays empty.
  --force can exit 74 and leave an empty lock in the moved root. Old staging
  can cause exit 64. Stop writers. Save both roots, locks, staging and backups.
  Retry with a never-used base. Before name reuse, check the same mount for
  the moved root and absence of the old name. Avoid fixed delays (see README).
  Check the host manifest, inventory, READY and members/ID/TAG in "$base/3.31.0".
Use a prepared dataset root:
  Unset TAFFISH_NEXTCLADE_DATASET_INSTALL_ROOT. Verify this root with auto-mount on.
  root=/absolute/root/3.31.0
  target=/opt/taffish/datasets/nextclade
  Read-only roots: use paths without whitespace, commas, colons or glob characters.
    TAFFISH_NEXTCLADE_DATASET_PATH="$root" TAFFISH_CONTAINER_BACKEND=BACKEND \
      taf-nextclade nextclade-datasets verify
  Manual fallback disables discovery and preserves the integrity marker:
    marker=TAFFISH_NEXTCLADE_DATASET_MOUNTED=1
    TAFFISH_NEXTCLADE_DATASET_AUTO_MOUNT=0 \
      TAFFISH_DOCKER_RUN_ARGS="-v $root:$target:ro -e $marker" \
      TAFFISH_CONTAINER_BACKEND=docker taf-nextclade nextclade-datasets verify
    TAFFISH_NEXTCLADE_DATASET_AUTO_MOUNT=0 \
      TAFFISH_PODMAN_RUN_ARGS="-v $root:$target:ro -e $marker" \
      TAFFISH_CONTAINER_BACKEND=podman taf-nextclade nextclade-datasets verify
    TAFFISH_NEXTCLADE_DATASET_AUTO_MOUNT=0 \
      TAFFISH_APPTAINER_RUN_ARGS="--bind $root:$target:ro --env $marker" \
      TAFFISH_CONTAINER_BACKEND=apptainer taf-nextclade nextclade-datasets verify
  After verify, rerun the same assignments with nextclade run and the member
  path printed by nextclade-datasets path as --input-dataset.
Browser service by backend:
  Docker:
    TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:8765:8000" \
      TAFFISH_CONTAINER_BACKEND=docker taf-nextclade \
      nextclade-web --port 8000 --host-port 8765
  Podman:
    TAFFISH_PODMAN_RUN_ARGS="-p 127.0.0.1:8765:8000" \
      TAFFISH_CONTAINER_BACKEND=podman taf-nextclade \
      nextclade-web --port 8000 --host-port 8765
  Apptainer (shared host network; no -p):
    TAFFISH_CONTAINER_BACKEND=apptainer taf-nextclade \
      nextclade-web --port 8765 --host-port 8765
  Wait for "Nextclade Web is ready", then open http://127.0.0.1:8765/.
  On a remote host use the printed SSH tunnel. Press Ctrl-C to stop. The helper
  has no authentication or TLS; keep it on loopback. Normal Web dataset discovery
  needs network. The browser does not automatically see datasets mounted for the CLI.
  With Apptainer, choose an unused host port allowed by site/firewall policy.
  Keep names and results private. About may fetch GitHub avatars.
  Block external requests for local-only use. Keep the service on loopback.
  Optional persistent HTTP log, before any backend command above:
    export TAFFISH_NEXTCLADE_WEB_LOG_FILE="$PWD/web session.log"
Immediate notes:
  The first non-option names a program. For spaces, quote as '"input file.fasta"'.
  Use "taf-nextclade nextclade run ...", not "taf-nextclade run ...".
  Pin the dataset tag. Check counts, match by index and read CSV/TSV by header.
  Use run --in-order for input order. Invalid UTF-8 can make run --output-all
  exit 1 and leave partial files. Discard failed results. Use a fresh directory.
Key outputs:
  --output-all writes aligned FASTA, CSV/TSV, JSON, translations and tree files.
  Keep originals. Use fresh paths for --output-* and Web logs.
  After the index loads, nextclade dataset get --output-zip can truncate an
  existing file on archive failure. Check exit 0 and ZIP integrity before use.
Wrapper options:
  taf-nextclade --help       Show this TAFFISH help.
  taf-nextclade --version    Show TAFFISH wrapper version.
  taf-nextclade --compile    Print the generated wrapper shell.
  taf-nextclade -- --help    Pass option-leading input to default nextclade.
