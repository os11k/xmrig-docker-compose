xmrig-docker-compose
============

Credits:
https://github.com/khell/xmrig-docker

Docker Compose setup for mining Monero with [P2Pool](https://github.com/SChernykh/p2pool):
a decentralized pool with no operator and no fee. P2Pool pays your share of every
block it finds straight to your wallet in the Monero block itself, so there is no
pool account, no minimum payout and nobody holding your coins.

Three containers:

| Container | What | Built from |
|-----------|------|------------|
| `monerod` | Your own pruned Monero node (about 100 GB) | Official release v0.18.5.5, SHA-256 from the GPG-signed `hashes.txt` |
| `p2pool` | P2Pool node on the nano sidechain (or mini) | Official release v4.19, SHA-256 from the GPG-signed `sha256sums.txt.asc` |
| `xmrig` | XMRig miner, connected to P2Pool | XMRig v6.27.0 source at a pinned commit, developer donation set to 0% |

Base images are pinned by digest.

### Requirements

- Docker with the Compose plugin.
- About 100 GB of free disk for the pruned Monero node (more as it grows).
- A Monero **primary** address (it starts with `4`). Subaddresses (starting with `8`)
  cannot receive P2Pool payouts in this setup. **If you do not set `WALLET` in `.env`,
  you mine to the repo author's address** (`47awNe...`), so set your own.

### Usage

```
mkdir -p /docker && cd /docker
git clone https://github.com/os11k/xmrig-docker-compose.git
cd xmrig-docker-compose
cp sample.env .env      # then set WALLET to your own address in .env
docker compose up -d --build
docker compose logs -f
```

The first start of `monerod` downloads and checks the whole blockchain, which takes
one to a few days. P2Pool waits for the node and XMRig waits for P2Pool, so mining
starts by itself once the node is synced.

Check progress:

```
docker compose logs --tail 5 monerod     # "Synced 1234/3836700"
docker compose logs --tail 20 p2pool
docker compose logs --tail 20 xmrig      # hashrate, "accepted" shares
```

Your shares and payouts are also visible on https://nano.p2pool.observer
(or https://mini.p2pool.observer) by searching for your wallet address.

### Which sidechain

- `--nano` (default): for one or two home PCs. Shares are easier to find, so small
  miners get paid more regularly.
- `--mini`: for a few to tens of kH/s.

Set `P2POOL_CHAIN` and the matching `P2POOL_P2P_PORT` in `.env` (nano 37890, mini 37888).

### Ports

- `18080/tcp`: Monero p2p. Forwarding it on your router helps the network, but is optional.
- `37890/tcp` (nano) or `37888/tcp` (mini): P2Pool p2p. Forwarding helps your node find
  peers, but is optional.
- P2Pool's stratum port 3333 and the Monero RPC/ZMQ ports stay inside the Docker network.
  To mine from other machines on your LAN, add `- "3333:3333"` under `p2pool` `ports:` and
  point their XMRig at `<this host>:3333`.

If your router or DNS blocks crypto-mining domains (common in ad-block lists), P2Pool
may not find its first peers; allow `p2pool.io` there.

### Host configuration for better hashrate

Huge pages (2.5 GB for the RandomX dataset):

```
echo 'vm.nr_hugepages = 1280' | sudo tee /etc/sysctl.d/90-xmrig-hugepages.conf
sudo sysctl -p /etc/sysctl.d/90-xmrig-hugepages.conf
```

MSR tweak (+5-15 % hashrate; XMRig applies it from the privileged container and
restores it on exit):

```
echo msr | sudo tee /etc/modules-load.d/msr.conf
echo 'options msr allow_writes=on' | sudo tee /etc/modprobe.d/msr.conf
sudo modprobe msr allow_writes=on
```

More: https://xmrig.com/docs/miner/randomx-optimization-guide/msr

XMRig runs at idle CPU priority (`--cpu-priority=0`), so other programs on the box win
when they need the CPU.

### Updating

Versions and checksums are build arguments at the top of each Dockerfile
(`monerod/`, `p2pool/`, `xmrig/`). To update, check the new release's signature,
put the new version and SHA-256 (or commit for XMRig) there, then
`docker compose up -d --build`.

### Donations
If this image helped you mine Monero, please feel free to send a donation my way!

* XMR:`47awNeyfVMgBxARBh19jSFCPTDxuFbVdyD9evJgr69b1TCVAcXEAzvNdjjPZ8ErEegBWysdoducfvH7W5DUEBbMBQuCXnQT`
* BTC:`3HsqyC1434CPoffZv9ygptHAyKCFijYefR`
* ETH:`0x8c067F138684cebF7e39BF6F1D113C273D14Eff6`
* ADA:`addr1q8a8j3v0aqqxhvkprrkp858qyrmzw63ke0ykpmqwnfpp0rfpxs6qm3uphaf0xnjq55u8kqgflaz02322298r2nukpkps8xmm85`
