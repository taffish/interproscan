FROM interpro/interproscan:5.77-108.0@sha256:e9483dc0f22c6da38043ee05d35cc7e5b895c3386fa21d7895b97658e9a7fcf6

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=interproscan
ENV INTERPROSCAN_HOME=/opt/interproscan
ENV PATH=/opt/interproscan:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

COPY docker/taf-interproscan-entrypoint /usr/local/bin/taf-interproscan-entrypoint

RUN set -eux; \
    chmod 0755 /usr/local/bin/taf-interproscan-entrypoint; \
    ln -sf /opt/interproscan/interproscan.sh /usr/local/bin/interproscan.sh; \
    taf-interproscan-entrypoint -version 2>&1 | grep -F "InterProScan version 5.77-108.0" >/dev/null; \
    taf-interproscan-entrypoint -help 2>&1 | grep -F "Available analyses:" >/dev/null; \
    test -s /opt/interproscan/test_single_protein.fasta; \
    test -s /opt/interproscan/interproscan.properties; \
    test ! -e /opt/interproscan/data; \
    taf-interproscan-entrypoint -i /opt/interproscan/test_single_protein.fasta -f TSV -o /tmp/taf-interproscan.tsv -dp 2>&1 | grep -F "InterProScan data directory is not mounted" >/dev/null; \
    test -x /opt/interproscan/bin/hmmer/hmmer3/3.3/hmmscan; \
    test -x /opt/interproscan/bin/hmmer/hmmer3/3.3/hmmsearch; \
    /opt/interproscan/bin/hmmer/hmmer3/3.3/hmmscan -h 2>&1 | grep -F "HMMER" >/dev/null

ENTRYPOINT []
WORKDIR /opt/interproscan
