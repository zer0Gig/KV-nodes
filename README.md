# zer0Gig — Local 0G KV Node Setup

Runs a local `0g-storage-kv` instance so the agent-runtime's
`memoryService` and `storageService.kvSet/kvGet` can persist data
**across restarts**.

0G does not host a public KV Node for testnet — the IP
`3.101.147.150:6789` that appears in the docs is a dead AWS EC2 instance.
Self-hosting is the only option right now.

This directory contains:
- `generate-config.js` — generates `config.toml` with the exact stream
  IDs the agent-runtime uses (keccak256 of `zer0gig:kv`, `agent:N:memories`, etc.)
- `config.toml` — pre-generated for agents 1..100 (regenerate if you
  register more)
- `package.json` — only for running the generator
- This README

## Quick Start (Windows + WSL)

Recommended path since 0G ships Linux binaries but not Windows.

### 1. Open WSL (Ubuntu)

If you don't have WSL yet:
```powershell
wsl --install -d Ubuntu
```
Then reboot and launch "Ubuntu" from the Start menu.

### 2. Download the Linux binary (v1.5.1)

Inside WSL:
```bash
mkdir -p ~/zer0gig-kv
cd ~/zer0gig-kv
curl -L -o zgs_kv_linux.zip \
  https://github.com/0gfoundation/0g-storage-kv/releases/download/v1.5.1/zgs_kv_linux.zip
unzip zgs_kv_linux.zip
chmod +x zgs_kv
```

### 3. Copy the pre-generated config

From inside WSL, the zer0Gig project is at `/mnt/c/Users/hansg/hansproject/0g_hackathon/`:
```bash
cp /mnt/c/Users/hansg/HansProject/0G_Hackathon/Project/kv-node/config.toml .
```

### 4. Create the log config file the binary requires

```bash
cat > log_config <<'EOF'
trace,h2=off,hyper=off,jsonrpsee_core=off,jsonrpsee_ws_server=warn,runtime=warn,storage_with_stream=warn
EOF
```

### 5. Run the KV node

```bash
./zgs_kv --config config.toml
```

You should see logs like:
```
INFO ... storage_with_stream: listening on 0.0.0.0:6789
INFO ... log_entry_sync: syncing from block ...
```

Leave this terminal open. The node will start indexing the zer0Gig
streams from 0G testnet (takes a few minutes on first run).

### 6. Verify it's reachable from Windows

Open a regular Windows PowerShell (NOT WSL) and run:
```powershell
curl http://localhost:6789
```
You should get a JSON-RPC error like `{"jsonrpc":"2.0","error":{...}}` —
that means the port is open and responding.

### 7. Point the agent-runtime at localhost

In `Project/agent-runtime/.env`, set:
```
OG_KV_NODE_RPC=http://localhost:6789
```

Restart the agent-runtime (`npm run start:platform`).

Logs should show:
```
[Storage] KV Node endpoint: http://localhost:6789
[KV Node] Write client initialized (flow=0x22e03a6a...)
[KV Node] Wrote zer0gig:kv/... (tx=0x...)
```

**Chat with the bot, stop the agent-runtime, start it again, chat
again — the bot will remember.** Memory now persists via the 0G KV
Node locally.

## macOS Setup

Swap step 2 for:
```bash
curl -L -o zgs_kv_mac.zip \
  https://github.com/0gfoundation/0g-storage-kv/releases/download/v1.5.1/zgs_kv_mac.zip
unzip zgs_kv_mac.zip
chmod +x zgs_kv
```
Everything else is identical.

## Regenerating the config

If you register agents beyond ID 100:
```bash
cd Project/kv-node
# Edit generate-config.js → bump AGENT_ID_RANGE_END
npm run generate
# Copy the new config.toml into ~/zer0gig-kv/ and restart zgs_kv
```

## Production deployment (post-demo)

For Railway / cloud hosting, wrap this in a Docker image:
1. Start from `ubuntu:22.04`
2. Download `zgs_kv_linux.zip`, extract, `chmod +x`
3. Copy `config.toml` + `log_config`
4. Expose port 6789
5. `CMD ["./zgs_kv", "--config", "config.toml"]`

Railway: deploy as a separate service, grab the public URL, update
`OG_KV_NODE_RPC` in agent-runtime's env vars.

## Troubleshooting

**KV node starts but agent-runtime still logs circuit breaker warnings**
- Check port: `lsof -i :6789` in WSL, should show zgs_kv
- Check the agent's new env: `echo $OG_KV_NODE_RPC` in the runtime shell

**`[KV Node] Read exception: ... timeout`**
- First start takes a few minutes to sync stream data from 0G testnet
- Circuit breaker will open for 5 min after 2 failures; wait for it to
  close once the node is synced

**Agent logs show keccak256 stream that's not in config**
- You registered an agent ID outside the 1..100 range
- Regenerate: update `AGENT_ID_RANGE_END` in `generate-config.js`, run
  `npm run generate`, restart `zgs_kv`
