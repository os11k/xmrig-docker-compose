# P2Pool from the official release, checked against the SHA-256 in the
# release's sha256sums.txt.asc (GPG-signed by SChernykh, key
# 1FCA AB4D 3DC3 310D 16CB D508 C47F 82B5 4DA8 7ADF).
# debian:trixie-slim
FROM debian@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979
ARG P2POOL_VERSION=v4.19
ARG P2POOL_SHA256=c42ba92288309cf322b48febdd0db2f97ba322d460ef778907fb0f5dc809c91c
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl \
 && curl -fsSL -o /tmp/p2pool.tar.gz "https://github.com/SChernykh/p2pool/releases/download/${P2POOL_VERSION}/p2pool-${P2POOL_VERSION}-linux-x64.tar.gz" \
 && echo "${P2POOL_SHA256}  /tmp/p2pool.tar.gz" | sha256sum -c - \
 && tar -xzf /tmp/p2pool.tar.gz -C /tmp \
 && install -m 0755 "/tmp/p2pool-${P2POOL_VERSION}-linux-x64/p2pool" /usr/local/bin/p2pool \
 && rm -rf /tmp/p2pool* \
 && apt-get purge -y curl && apt-get autoremove -y && rm -rf /var/lib/apt/lists/* \
 && useradd --system --uid 1000 --home-dir /data p2pool \
 && mkdir -p /data && chown p2pool:p2pool /data
USER p2pool
WORKDIR /data
ENTRYPOINT ["p2pool"]
