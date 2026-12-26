# XMRig built from a pinned release commit with the developer donation set to 0.
# debian:trixie-slim
FROM debian@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979 AS build
# xmrig v6.27.0
ARG XMRIG_COMMIT=be97bc8f864fdd94b1c336c8ee62136578f0b080
RUN apt-get update \
 && apt-get install -y --no-install-recommends git ca-certificates build-essential cmake libuv1-dev libssl-dev libhwloc-dev \
 && rm -rf /var/lib/apt/lists/*
RUN git clone https://github.com/xmrig/xmrig.git /src \
 && cd /src && git checkout --detach "$XMRIG_COMMIT" \
 && test "$(git rev-parse HEAD)" = "$XMRIG_COMMIT" \
 && sed -i -r 's/k([[:alpha:]]*)DonateLevel = [[:digit:]]+/k\1DonateLevel = 0/g' src/donate.h \
 && grep -q 'kDefaultDonateLevel = 0' src/donate.h && grep -q 'kMinimumDonateLevel = 0' src/donate.h \
 && mkdir build && cd build && cmake .. -DCMAKE_BUILD_TYPE=Release && make -j"$(nproc)"

# debian:trixie-slim
FROM debian@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979
RUN apt-get update \
 && apt-get install -y --no-install-recommends libuv1t64 libssl3t64 libhwloc15 \
 && rm -rf /var/lib/apt/lists/*
COPY --from=build /src/build/xmrig /usr/local/bin/xmrig
ENTRYPOINT ["xmrig"]
