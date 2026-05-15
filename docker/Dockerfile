ARG CRAQ_VERSION=1.10
ARG NUMPY_VERSION=1.26.4
ARG MATPLOTLIB_VERSION=3.8.4
ARG BIOPYTHON_VERSION=1.87
ARG PYTHON_CIRCOS_VERSION=0.3.0
ARG REQUESTS_VERSION=2.32.5

FROM python:3.11-slim-bookworm

ARG CRAQ_VERSION
ARG NUMPY_VERSION
ARG MATPLOTLIB_VERSION
ARG BIOPYTHON_VERSION
ARG PYTHON_CIRCOS_VERSION
ARG REQUESTS_VERSION

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            bc \
            ca-certificates \
            curl \
            minimap2 \
            perl \
            samtools; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir --only-binary=:all: \
      "numpy==${NUMPY_VERSION}" \
      "matplotlib==${MATPLOTLIB_VERSION}" \
      "biopython==${BIOPYTHON_VERSION}" \
      "python-circos==${PYTHON_CIRCOS_VERSION}" \
      "requests==${REQUESTS_VERSION}"

WORKDIR /tmp/build/craq

RUN set -eux; \
    curl -fsSL "https://github.com/JiaoLaboratory/CRAQ/archive/refs/tags/v${CRAQ_VERSION}.tar.gz" -o craq.tar.gz; \
    mkdir -p /opt/craq; \
    tar -xzf craq.tar.gz -C /opt/craq --strip-components=1; \
    printf "%s\n" "${CRAQ_VERSION}" > /opt/craq/VERSION; \
    chmod -R a+rX /opt/craq; \
    chmod 0755 /opt/craq/bin/craq /opt/craq/src/*.sh /opt/craq/src/*.pl /opt/craq/src/*.py; \
    printf '#!/bin/sh\nperl /opt/craq/bin/craq "$@"\n' > /usr/local/bin/craq; \
    chmod 0755 /usr/local/bin/craq

ENV PATH=/opt/craq/bin:/opt/craq/src:${PATH}
ENV CRAQ_HOME=/opt/craq

RUN set -eux; \
    test "$(cat /opt/craq/VERSION)" = "${CRAQ_VERSION}"; \
    command -v craq >/dev/null; \
    command -v perl >/dev/null; \
    command -v bash >/dev/null; \
    command -v samtools >/dev/null; \
    command -v minimap2 >/dev/null; \
    command -v bc >/dev/null; \
    craq -h 2>&1 | grep -F "CRAQ Version" >/dev/null; \
    samtools --version | grep -F "samtools" >/dev/null; \
    minimap2 --version >/dev/null; \
    python -c "import matplotlib, pycircos, Bio, requests"

RUN set -eux; \
    mkdir -p /tmp/taf-craq-smoke; \
    cd /tmp/taf-craq-smoke; \
    cp /opt/craq/Example/Genome.fa .; \
    cp /opt/craq/Example/SMS_sort.bam* .; \
    cp /opt/craq/Example/NGS_sort.bam* .; \
    craq -g Genome.fa -sms SMS_sort.bam -ngs NGS_sort.bam -rw 1500 -pl T -D Output >/tmp/taf-craq-smoke.log 2>&1; \
    test -s Output/runAQI_out/out_final.Report; \
    test -s Output/runAQI_out/out_regional.Report; \
    test -s Output/runAQI_out/out_circos.pdf; \
    rm -rf /tmp/taf-craq-smoke /tmp/taf-craq-smoke.log

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=craq
