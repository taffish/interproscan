taf-interproscan 5.77-108.0-r1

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
  --               Stop wrapper option parsing and pass following args to
                   the default InterProScan entrypoint

Default upstream command:
  taf-interproscan -- -help
  taf-interproscan -- -version
  taf-interproscan -i proteins.faa -f TSV,XML,GFF3 -d iprscan_out -cpu 8 -dp

Command mode:
  taf-interproscan interproscan.sh -version
  taf-interproscan interproscan.sh -help
  taf-interproscan java -version
  taf-interproscan python3 --version
  taf-interproscan sh -lc 'ls /opt/interproscan/bin | head'

Data requirement:
  This app does not bundle the large InterProScan data archive. Download the
  matching interproscan-data-5.77-108.0.tar.gz package from the official EBI
  distribution, verify its md5 file, extract it, and mount the extracted data
  directory at:

    /opt/interproscan/data

  Docker data mount example:
    TAFFISH_DOCKER_RUN_ARGS="-v /path/to/data:/opt/interproscan/data:ro"

Common workflows:
  taf-interproscan -i proteins.faa -f TSV,XML,GFF3 -d iprscan_out -cpu 8 -dp
  taf-interproscan -i proteins.faa -f TSV -d iprscan_go -dp -goterms -pa
  taf-interproscan -i transcripts.fa -t n -f GFF3,XML -d iprscan_nt -cpu 8 -dp

Common options:
  -i, --input FILE                 Input FASTA file
  -t, --seqtype p|n                Protein or nucleotide input
  -appl, --applications LIST       Comma-separated analyses to run
  -exclappl, --excl-applications   Comma-separated analyses to exclude
  -f, --formats LIST               TSV, XML, JSON, and/or GFF3
  -d, --output-dir DIR             Output directory
  -b, --output-file-base PREFIX    Output file base
  -o, --outfile FILE               Explicit output file for one format
  -cpu, --cpu N                    Number of CPU cores
  -T, --tempdir DIR                Temporary directory
  -dp, --disable-precalc           Disable EBI match lookup web service
  -iprlookup                       Include InterPro annotation
  -goterms                         Include Gene Ontology annotation
  -pa, --pathways                  Include pathway annotation

Network and reproducibility:
  InterProScan can use the EBI match lookup web service by default. For
  reproducible offline TAFFISH runs and flows, use -dp or --disable-precalc so
  calculations run against the mounted local data archive.

Platform:
  Native platform is linux/amd64. Docker and Podman request
  --platform linux/amd64 in src/main.taf; arm64 hosts use amd64 emulation, not
  native arm64 execution. Apptainer depends on host/site amd64 compatibility.

License:
  TAFFISH app packaging: Apache-2.0.
  Upstream InterProScan software: Apache-2.0.
  Member database binaries, models, data archives, and optional licensed
  analyses such as Phobius, SignalP, and TMHMM keep their own upstream terms.

Boundaries:
  This app packages the InterProScan software runtime only. It does not include
  the large InterProScan data archive, licensed analysis packages, or an
  offline mirror of the EBI match lookup service. Full analyses require mounted
  data and workflow-specific inputs.
