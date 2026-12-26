# Monero node (monerod) from the official release, checked against the
# SHA-256 in https://www.getmonero.org/downloads/hashes.txt (GPG-signed by
# binaryFate, key 81AC 591F E9C4 B65C 5806 AFC3 F0AF 4D46 2A0B DF92).
# debian:trixie-slim
FROM debian@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979
ARG MONERO_VERSION=v0.18.5.5
ARG MONERO_SHA256=143522112e46ff2a878e96986302da732fa51a34411e4a3a75e75c3775f82978
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl bzip2 \
 && curl -fsSL -o /tmp/monero.tar.bz2 "https://downloads.getmonero.org/cli/monero-linux-x64-${MONERO_VERSION}.tar.bz2" \
 && echo "${MONERO_SHA256}  /tmp/monero.tar.bz2" | sha256sum -c - \
 && tar -xjf /tmp/monero.tar.bz2 -C /tmp \
 && install -m 0755 /tmp/monero-x86_64-linux-gnu-*/monerod /usr/local/bin/monerod \
 && rm -rf /tmp/monero* \
 && apt-get purge -y curl bzip2 && apt-get autoremove -y && rm -rf /var/lib/apt/lists/* \
 && useradd --system --uid 1000 --home-dir /data monero \
 && mkdir -p /data && chown monero:monero /data
USER monero
ENTRYPOINT ["monerod"]
