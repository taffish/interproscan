taf-interproscan 5.77-108.0-r3

TAFFISH wrapper for InterProScan 5.77-108.0, the InterPro software runtime for
protein family, domain, site, GO-term, pathway, and functional annotation.

Usage:
  taf-interproscan [-h | --help]
  taf-interproscan [-v | --version]
  taf-interproscan [INTERPROSCAN_OPTIONS...] -i input.fa
  taf-interproscan -- [INTERPROSCAN_ARGS...]
  taf-interproscan COMMAND [ARGS...]
  taf-interproscan --compile [ARGS...]

Wrapper options:
  -h, --help       Show this TAFFISH app help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Pass following args to the default InterProScan entrypoint

Default upstream command:
  taf-interproscan -- -help
  taf-interproscan -- -version
  taf-interproscan -i proteins.faa -f TSV,XML,GFF3 -d iprscan_out -cpu 8 -dp

Command mode:
  taf-interproscan interproscan.sh -version
  taf-interproscan interproscan-download-data --help
  taf-interproscan java -version
  taf-interproscan ls /opt/interproscan/bin

Data requirement:
  This app packages the InterProScan software runtime only. It does not bundle
  the large interproscan-data-5.77-108.0.tar.gz archive. Full analyses require
  the matching data directory mounted at:

    /opt/interproscan/data

  Prepare personal data:
    mkdir -p ~/.local/share/taffish/databases/interproscan
    cd ~/.local/share/taffish/databases/interproscan
    taf-interproscan interproscan-download-data

  Prepare administrator or shared-site data:
    sudo mkdir -p /usr/local/share/taffish/databases/interproscan
    sudo chown "$(id -u):$(id -g)" /usr/local/share/taffish/databases/interproscan
    cd /usr/local/share/taffish/databases/interproscan
    taf-interproscan interproscan-download-data
    sudo chmod -R a+rX /usr/local/share/taffish/databases/interproscan

  The helper writes 5.77-108.0/data under the current database root, downloads
  the official archive and .md5 file, verifies MD5, and leaves existing data
  unchanged unless --force is used. It downloads only when explicitly run.

Persistent reuse:
  Auto-mount priority:
    1. TAFFISH_INTERPROSCAN_DATA_PATH, if it points to a data directory.
    2. ~/.local/share/taffish/databases/interproscan/5.77-108.0/data
    3. /usr/local/share/taffish/databases/interproscan/5.77-108.0/data
    4. /opt/taffish/databases/interproscan/5.77-108.0/data

  One-off path:
    TAFFISH_INTERPROSCAN_DATA_PATH=/abs/path/interproscan-data \
    taf-interproscan -i proteins.faa -f TSV -d iprscan_out -dp

  Manual mount fallback:
    TAFFISH_INTERPROSCAN_AUTO_MOUNT=0 \
    TAFFISH_DOCKER_RUN_ARGS="-v /abs/path/interproscan-data:/opt/interproscan/data:ro" \
    taf-interproscan -i proteins.faa -f TSV -d iprscan_out -dp
    Use TAFFISH_PODMAN_RUN_ARGS for Podman. For Apptainer, use
    TAFFISH_APPTAINER_RUN_ARGS="--bind /abs/path/interproscan-data:/opt/interproscan/data:ro"

  Symlink note:
    auto-mount resolves symlinks to their physical target before binding. The
    target must be readable and visible to Docker Desktop, Podman, or Apptainer.

Common workflows:
  taf-interproscan -i proteins.faa -f TSV,XML,GFF3 -d iprscan_out -cpu 8 -dp
  taf-interproscan -i proteins.faa -f TSV -d iprscan_go -dp -goterms -pa
  taf-interproscan -i transcripts.fa -t n -f GFF3,XML -d iprscan_nt -cpu 8 -dp

Common options:
  -i, --input FILE                 Input FASTA file
  -t, --seqtype p|n                Protein or nucleotide input
  -appl, --applications LIST       Comma-separated analyses to run
  -f, --formats LIST               TSV, XML, JSON, and/or GFF3
  -d, --output-dir DIR             Output directory
  -cpu, --cpu N                    Number of CPU cores
  -T, --tempdir DIR                Temporary directory
  -dp, --disable-precalc           Disable EBI match lookup web service
  -goterms                         Include Gene Ontology annotation
  -pa, --pathways                  Include pathway annotation

Network and reproducibility:
  InterProScan can use the EBI match lookup web service by default. For
  reproducible offline TAFFISH runs and flows, use -dp or --disable-precalc.

Platform:
  Native platform is linux/amd64. Docker and Podman request --platform
  linux/amd64 in src/main.taf; arm64 hosts use amd64 emulation, not native
  arm64 execution. Apptainer depends on host/site amd64 compatibility.

Boundaries:
  This app does not include the InterProScan data archive, licensed analysis
  packages such as Phobius, SignalP, and TMHMM, PANTHER resources absent from
  the official software image without data, or an offline mirror of the EBI
  match lookup service. Smoke is offline and does not run full annotation.
