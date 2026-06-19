FROM interpro/interproscan:5.78-109.0@sha256:dc58b7c147fbbf00c2dd4f5ced42121fc1e8841fcbc7cc2c484380248ff76d11

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=interproscan
ENV INTERPROSCAN_HOME=/opt/interproscan
ENV PATH=/opt/interproscan:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

COPY docker/taf-interproscan-entrypoint /usr/local/bin/taf-interproscan-entrypoint
COPY docker/interproscan-download-data-5.78-109.0 /usr/local/bin/interproscan-download-data-5.78-109.0

RUN set -eux; \
    chmod 0755 /usr/local/bin/taf-interproscan-entrypoint /usr/local/bin/interproscan-download-data-5.78-109.0; \
    ln -sf /opt/interproscan/interproscan.sh /usr/local/bin/interproscan.sh; \
    ln -sf /usr/local/bin/interproscan-download-data-5.78-109.0 /usr/local/bin/interproscan-download-data; \
    taf-interproscan-entrypoint -version 2>&1 | grep -F "InterProScan version 5.78-109.0" >/dev/null; \
    taf-interproscan-entrypoint -help 2>&1 | grep -F "Available analyses:" >/dev/null; \
    interproscan-download-data --help 2>&1 | grep -F "Download and prepare the InterProScan 5.78-109.0 data archive" >/dev/null; \
    tmp=/tmp/taf-interproscan-data-helper; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}"; \
    (cd "${tmp}" && interproscan-download-data --dry-run 2>&1 | grep -F "Archive URL: https://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.78-109.0/alt/interproscan-data-5.78-109.0.tar.gz" >/dev/null); \
    mkdir -p "${tmp}/existing/5.78-109.0/data"; \
    interproscan-download-data --db-root "${tmp}/existing" 2>&1 | grep -F "Existing DBROOT/5.78-109.0/data directory found: ${tmp}/existing/5.78-109.0/data" >/dev/null; \
    rm -rf "${tmp}"; \
    test -s /opt/interproscan/test_single_protein.fasta; \
    test -s /opt/interproscan/interproscan.properties; \
    test ! -e /opt/interproscan/data; \
    taf-interproscan-entrypoint -i /opt/interproscan/test_single_protein.fasta -f TSV -o /tmp/taf-interproscan.tsv -dp 2>&1 | grep -F "InterProScan data directory is not mounted" >/dev/null; \
    test -x /opt/interproscan/bin/hmmer/hmmer3/3.3/hmmscan; \
    test -x /opt/interproscan/bin/hmmer/hmmer3/3.3/hmmsearch; \
    /opt/interproscan/bin/hmmer/hmmer3/3.3/hmmscan -h 2>&1 | grep -F "HMMER" >/dev/null

ENTRYPOINT []
WORKDIR /opt/interproscan
