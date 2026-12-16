# ElectrumX for Blackcoin (`electrumx-blk`)

Blackcoin-compatible ElectrumX server supporting **Blackcoin More** (`v26.2+` / `v28.4+`), Proof-of-Stake, SegWit, and both **mainnet** (`Blackcoin`) and **testnet** (`BlackcoinTestnet`).

---

## Requirements

- **`uv`** (`curl -LsSf https://astral.sh/uv/install.sh | sh`)
- **Python** `>= 3.12` — recommended via `uv` (`uv python install 3.12`), which bundles `Python.h` headers so `python3-dev` from `apt` is not needed
- **Blackcoin More daemon (`blackmored`)** synced with `txindex=1` enabled in `blackmore.conf` *(verify with `blackmore-cli getindexinfo` → `"txindex": { "synced": true }`)*
- **One database engine** (LevelDB or RocksDB)

---

## Choosing a Database Engine (LevelDB vs RocksDB)

| | **LevelDB** (`plyvel`) | **RocksDB** (`rocksdb-ng`) |
| :--- | :--- | :--- |
| **Best for** | Reusing an existing LevelDB DB or older Linux distros | Fresh full resync on an SSD |
| **OS requirement** | `libleveldb-dev` (any Ubuntu/Debian) | `librocksdb-dev` **`8.x–10.x`** (Ubuntu 24.04 / Debian 13; *not* 22.04 / Debian 12) |
| **Sync & load** | Plenty fast for Blackcoin (~20M mainnet / ~6.3M testnet txs) | Faster initial sync (multi-threaded compaction, 32 MB SST files) |
| **Crash safety** | Good (`sync=True` batches) | Stronger (`use_fsync=True`) |
| **Switching** | Cannot open a RocksDB folder | Cannot open a LevelDB folder (requires full resync) |

Check your server's RocksDB version before picking `rocksdb`:

```bash
apt-cache policy librocksdb-dev
```

---

## Installation Options (Extras)

ElectrumX requires **at least one database backend** extra. Performance extras (`uvloop`, `orjson`) are strongly recommended for production servers.

| Extra | Package | Purpose | Recommendation |
| :--- | :--- | :--- | :--- |
| **`leveldb`** | `plyvel` | LevelDB backend (`DB_ENGINE=leveldb`) | Pick **one** DB engine |
| **`rocksdb`** | `rocksdb-ng` | RocksDB backend (`DB_ENGINE=rocksdb`, faster on SSD) | Pick **one** DB engine *(requires `librocksdb-dev` 8–10; or install both `[leveldb,rocksdb]`)* |
| **`uvloop`** | `uvloop` | Faster `asyncio` event loop | **Recommended** |
| **`orjson`** | `orjson` | Faster JSON-RPC serialization | **Recommended** |
| `dev` | `objgraph` | Memory debugging | Optional |

> **Note:** Blackcoin (`ScryptMixin`) uses Python's built-in `hashlib.scrypt` (OpenSSL 1.1.0+). None of the other altcoin hash extras in `pyproject.toml` are needed.

---

## Step-by-Step Setup (`uv tool`)

Run these commands as the Linux user that will run the ElectrumX service (e.g. `blackcoin`).

### 1. Install System Build Libraries

Pick the line matching your `DB_ENGINE` *(no `python3-dev` needed when using `uv`-managed Python)*:

```bash
# LevelDB:
sudo apt update && sudo apt install -y libleveldb-dev build-essential

# RocksDB (requires RocksDB 8–10, e.g. Ubuntu 24.04 / Debian 13):
sudo apt update && sudo apt install -y librocksdb-dev build-essential pkg-config
```

### 2. Install Python with `uv` & Clone the `electrumx-blk` Branch

```bash
uv python install 3.12
git clone -b electrumx-blk https://github.com/CoinBlack/electrumx-blk.git /home/blackcoin/electrumx-blk
```

*(If installing alongside an older checkout, clone into a separate directory such as `/home/blackcoin/electrumx-blk-ng` and adjust the paths below accordingly.)*

### 3. Install in Editable Mode with `uv tool`

Pick the line matching your `DB_ENGINE`:

```bash
# RocksDB + uvloop + orjson:
uv tool install --python 3.12 --python-preference only-managed --editable "/home/blackcoin/electrumx-blk[rocksdb,uvloop,orjson]"

# LevelDB + uvloop + orjson:
uv tool install --python 3.12 --python-preference only-managed --editable "/home/blackcoin/electrumx-blk[leveldb,uvloop,orjson]"
```

### 4. Verify Binaries Are on `PATH`

```bash
which electrumx_server electrumx_rpc
```

Expected output:

```text
/home/blackcoin/.local/bin/electrumx_server
/home/blackcoin/.local/bin/electrumx_rpc
```

*(If `which` returns nothing, add `~/.local/bin` to your shell `PATH` with `uv tool update-shell && exec $SHELL -l`.)*

**Why `uv tool install --editable`?**
- `uv` manages an isolated environment under `~/.local/share/uv/tools/e-x/` using `~/.local/share/uv/python/` — no `.venv` inside the repo and no `source .venv/bin/activate` needed.
- `electrumx_server` and `electrumx_rpc` are installed directly in `~/.local/bin/` and can be run from anywhere.
- Editable mode (`--editable`) imports straight from your git checkout (`src/electrumx`), so `git pull` updates take effect immediately on restart.
- Works cleanly with systemd `ProtectHome=read-only` (all `~/.local/bin` and `~/.local/share/uv/*` paths only need read access at runtime).

---

## Configuration Example

Create `/etc/electrumx-blk.conf` (mainnet) or `/etc/electrumx-tblk.conf` (testnet):

```ini
# Mainnet: COIN=Blackcoin, NET=mainnet, RPC port 15715
# Testnet: COIN=BlackcoinTestnet, NET=testnet, RPC port 25715
COIN=BlackcoinTestnet
NET=testnet

DB_ENGINE=leveldb
DB_DIRECTORY=/home/blackcoin/electrumx_db/tBLK/
DAEMON_URL=http://rpcuser:rpcpass@127.0.0.1:25715/

# Services to bind (rpc://:8001 binds to localhost by default)
SERVICES=tcp://:20011,ssl://:20012,ws://:20013,wss://:20014,rpc://:8001
REPORT_SERVICES=tcp://electrum.example.com:20011,ssl://electrum.example.com:20012,ws://electrum.example.com:20013,wss://electrum.example.com:20014

# Performance & peer discovery (requires [uvloop] extra)
EVENT_LOOP_POLICY=uvloop
PEER_DISCOVERY=on
MAX_SESSIONS=250
INITIAL_CONCURRENT=100
CACHE_MB=450

# Rate limits (generous enough for Electrum-BLK --full-sync clients)
COST_SOFT_LIMIT=50000
COST_HARD_LIMIT=200000
BANDWIDTH_UNIT_COST=100000

SSL_CERTFILE=/etc/letsencrypt/live/electrum.example.com/fullchain.pem
SSL_KEYFILE=/etc/letsencrypt/live/electrum.example.com/privkey.pem
```

> Make sure `DB_ENGINE` matches the extra you installed in Step 3 (`leveldb` or `rocksdb`) and the format of any existing `DB_DIRECTORY`. (`REORG_LIMIT` defaults to `500` for Blackcoin/BlackcoinTestnet.)

---

## Systemd Service Example

Create `/etc/systemd/system/electrumx-tblk.service` (or `electrumx-blk.service` for mainnet):

```ini
[Unit]
Description=ElectrumX Blackcoin Server Testnet
After=network-online.target
#Requires=blackmore-tblk.service
After=blackmore-tblk.service

[Service]
EnvironmentFile=/etc/electrumx-tblk.conf

# Absolute paths to uv tool binaries (systemd does not load ~/.bashrc PATH)
WorkingDirectory=/home/blackcoin/electrumx-blk
ExecStart=/home/blackcoin/.local/bin/electrumx_server
#ExecStop=/home/blackcoin/.local/bin/electrumx_rpc -p 8001 stop

User=blackcoin
Group=blackcoin

# --- Performance Tuning ---
LimitNOFILE=65535
TimeoutStopSec=2min
Restart=always
RestartSec=30s
Nice=-10
IOSchedulingClass=best-effort
IOSchedulingPriority=2

# --- Security Hardening ---
PrivateTmp=true
ProtectSystem=full
NoNewPrivileges=true
PrivateDevices=true
# MemoryDenyWriteExecute=true  # Do not enable: causes SIGABRT with uv standalone Python / rocksdb-ng
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictNamespaces=true
LockPersonality=true
CapabilityBoundingSet=
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM

# --- Path Protection ---
ProtectHome=read-only
ReadWritePaths=/home/blackcoin/electrumx_db/

[Install]
WantedBy=multi-user.target
```

Enable, start, and watch logs:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now electrumx-tblk
journalctl -u electrumx-tblk -f
```

---

## Full Resync / Switching DB Engine

If switching between `leveldb` and `rocksdb` (or resyncing after a `blackmored` upgrade):

1. Upgrade `blackmored` first and confirm `txindex` is synced (`blackmore-cli getindexinfo` → `"synced": true`).
2. Stop ElectrumX and move the old DB directory out of the way (RocksDB cannot open a LevelDB folder and vice versa):
   ```bash
   sudo systemctl stop electrumx-tblk
   mv /home/blackcoin/electrumx_db/tBLK /home/blackcoin/electrumx_db/tBLK.old
   mkdir -p /home/blackcoin/electrumx_db/tBLK
   ```
3. Update `DB_ENGINE` in `/etc/electrumx-tblk.conf` *(optionally raise `CACHE_MB=1200` during initial sync if you have spare RAM)*.
4. Start the service and watch sync progress (`journalctl -u electrumx-tblk -f`), then remove `tBLK.old` once verified.

---

## Zero-Downtime Migration (Pre-Sync Before Cutover)

When migrating an active server (e.g. older `.venv` + LevelDB → `uv tool` + RocksDB), you can pre-sync the new databases in parallel on temporary localhost RPC-only ports (`8100` / `8101`) with `PEER_DISCOVERY=off` while your live servers keep running. Cutover downtime is only a few seconds.

### 1. Check System Build Libraries

```bash
apt-cache policy librocksdb-dev build-essential pkg-config
```

Install any missing packages *(requires RocksDB `8.x–10.x`, e.g. Ubuntu 24.04 / Debian 13; otherwise use `leveldb`)*:

```bash
sudo apt update && sudo apt install -y librocksdb-dev build-essential pkg-config
```

### 2. Install `electrumx-blk-ng` & Create New DB Directories (as `blackcoin`)

*(Does not touch the running `.venv` or live services.)*

```bash
uv python install 3.12
git clone -b electrumx-blk https://github.com/CoinBlack/electrumx-blk.git /home/blackcoin/electrumx-blk-ng
uv tool install --python 3.12 --python-preference only-managed --editable "/home/blackcoin/electrumx-blk-ng[rocksdb,uvloop,orjson]"
mkdir -p /home/blackcoin/electrumx_db-ng/BLK /home/blackcoin/electrumx_db-ng/tBLK
```

### 3. Pre-Sync Testnet (~6 min, run inside `tmux` or `screen`)

Sources your live `/etc/electrumx-tblk.conf` for `DAEMON_URL`, overriding only DB, engine, ports, and peer discovery so nothing collides with the live server:

```bash
bash -c '
set -a
source /etc/electrumx-tblk.conf
DB_ENGINE=rocksdb
DB_DIRECTORY=/home/blackcoin/electrumx_db-ng/tBLK/
SERVICES=rpc://127.0.0.1:8101
REPORT_SERVICES=
PEER_DISCOVERY=off
PEER_ANNOUNCE=
set +a
/home/blackcoin/.local/bin/electrumx_server
'
```

- Wait for `caught up to height ...` and `header merkle cache populated`.
- Press `Ctrl-C` once and wait for `ElectrumX server terminated normally` so RocksDB flushes and closes cleanly.

### 4. Pre-Sync Mainnet (~25 min, one at a time to keep RAM/RPC calm)

```bash
bash -c '
set -a
source /etc/electrumx-blk.conf
DB_ENGINE=rocksdb
DB_DIRECTORY=/home/blackcoin/electrumx_db-ng/BLK/
SERVICES=rpc://127.0.0.1:8100
REPORT_SERVICES=
PEER_DISCOVERY=off
PEER_ANNOUNCE=
set +a
/home/blackcoin/.local/bin/electrumx_server
'
```

- Wait for `caught up to height ...` and `header merkle cache populated`.
- Press `Ctrl-C` once and wait for `ElectrumX server terminated normally`.

### 5. Instant Cutover & Verification

1. Update `/etc/electrumx-blk.conf` and `/etc/electrumx-tblk.conf`:
   ```ini
   DB_ENGINE=rocksdb
   DB_DIRECTORY=/home/blackcoin/electrumx_db-ng/BLK/   # (or tBLK/)
   ```
2. Update `/etc/systemd/system/electrumx-blk.service` and `/etc/systemd/system/electrumx-tblk.service`:
   ```ini
   WorkingDirectory=/home/blackcoin/electrumx-blk-ng
   ExecStart=/home/blackcoin/.local/bin/electrumx_server
   #ExecStop=/home/blackcoin/.local/bin/electrumx_rpc -p 8000 stop
   # MemoryDenyWriteExecute=true
   ReadWritePaths=/home/blackcoin/electrumx_db-ng/
   ```
3. *(Optional)* If upgrading `blackmored` at the same time, stop and upgrade `blackmored` now, start it, and confirm `blackmore-cli getindexinfo` shows `"synced": true`.
4. Reload systemd and switch over (catches up the last few blocks in ~1 second):
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart electrumx-tblk electrumx-blk
   ```
5. Verify both live instances:
   ```bash
   electrumx_rpc -p 8000 getinfo
   electrumx_rpc -p 8001 getinfo
   ```
6. Once verified stable, you can remove the old `/home/blackcoin/electrumx-blk` and `/home/blackcoin/electrumx_db` directories.

---

## Updating

### Normal Code Updates (Most Commits)

Because `uv tool install --editable` points directly at your git checkout, just pull and restart:

```bash
git -C /home/blackcoin/electrumx-blk pull
sudo systemctl restart electrumx-tblk
```

### When `pyproject.toml` Dependencies Change

Reinstall/upgrade the `e-x` tool environment, then restart:

```bash
git -C /home/blackcoin/electrumx-blk pull
uv tool upgrade e-x --reinstall
sudo systemctl restart electrumx-tblk
```

*(The package name in `pyproject.toml` is `e-x`, so `uv tool list`, `uv tool upgrade e-x`, and `uv tool uninstall e-x` all use `e-x`.)*
