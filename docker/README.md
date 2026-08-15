# Ollama + Open-WebUI

Compose files are provided for different platforms and runtimes. Pick the right one.

| Platform | Use | GPU? |
|---|---|---|
| Linux + NVIDIA / CPU-only anywhere | `docker-compose.yml` | NVIDIA via NVIDIA Container Toolkit (add `deploy.resources` block — see notes below). |
| **macOS (Intel or Apple Silicon)** | **`docker-compose.mac.yml`** | **Yes — Metal/MPS, but only because Ollama runs natively on the host.** |
| Windows + WSL2 + NVIDIA | `docker-compose.yml` | NVIDIA via WSL2. |
| macOS, want vLLM's OpenAI server in Docker | `docker-compose.vllm.mac.yml` | No — CPU-only (Docker on macOS can't reach Metal). Keep models 0.5–3B. |
| macOS, want vLLM **with** Apple GPU | `docker-compose.vllm-metal.mac.yml` | Yes — `vllm-metal` (MLX backend) runs natively on the host; only Open-WebUI is in Docker. |

Both vLLM files document their host prerequisites in a header comment at the
top of the file; read it before running them. They also need a Hugging Face
token for gated or rate-limited downloads — see
[Hugging Face User Access Token](#hugging-face-user-access-token-hf_token).

## Why a special file for Mac?

Docker Desktop on macOS runs containers inside a Linux VM. That VM **cannot access the Mac GPU (Metal / MPS)**. If you run Ollama in Docker on a Mac, it will fall back to **CPU only**, which is very slow for any non-trivial model.

The Mac compose file therefore runs Ollama **natively on macOS** (where it does use Metal/MPS) and only puts Open-WebUI and a one-shot model-puller in Docker. The container talks to the host Ollama via `host.docker.internal:11434`.

---

## Option A — Default (`docker-compose.yml`)

Runs everything in Docker. Best for Linux / servers / CI.

**Single service.** The `ollama` container starts the server, downloads the
configured models, warms one up, and only then reports healthy — so Open-WebUI
won't appear until the model is fully ready to chat.

```bash
docker compose up -d
docker compose logs -f ollama          # watch model download + warmup
open http://localhost:3000
```

Models to pull are controlled by the `MODELS` env var on the `ollama` service
(comma-separated, e.g. `"llama3.2:1b,mistral,nomic-embed-text"`). `PRELOAD_MODEL`
picks which one to pre-load into RAM. After editing:

```bash
docker compose up -d --force-recreate ollama
```

> First `up` may take a while as models are downloaded. The healthcheck has a
> `start_period: 10m` grace so Open-WebUI waits patiently; tune this in
> `docker-compose.yml` if your models are very large or your link is slow.

### Enabling NVIDIA GPU (Linux/WSL2)
Add this under the `ollama` service in `docker-compose.yml`:

```yaml
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

Requires the NVIDIA Container Toolkit on the host.

---

## Option B — macOS with MPS (`docker-compose.mac.yml`)

### One-time setup on the Mac host
```bash
# 1. Install Ollama natively
brew install ollama          # or download from https://ollama.com/download

# 2. Run it so the Docker VM can reach it.
#    Either start as a background service:
brew services start ollama
#    OR run in a terminal, binding to all interfaces:
OLLAMA_HOST=0.0.0.0:11434 ollama serve

# 3. Sanity check
curl http://localhost:11434/api/tags
```

> If `brew services start ollama` binds only to `127.0.0.1`, stop it and use the `OLLAMA_HOST=0.0.0.0:11434 ollama serve` form so the container can reach it through `host.docker.internal`.

### Start the UI + auto-pull models
```bash
docker compose -f docker-compose.mac.yml up -d
docker compose -f docker-compose.mac.yml logs -f ollama-model-puller
open http://localhost:3000
```

Models are configured the same way (`MODELS` env var on the `ollama-model-puller` service).

---

## Common settings

- **Web UI:** http://localhost:3000
- **Ollama API:** http://localhost:11434 — native (`/api/chat`, `/api/tags`) and
  OpenAI-compatible (`/v1/chat/completions`, `/v1/models`). OpenAI clients need
  an API key; any non-empty string works.
- **Tool calling** requires a model that advertises the `tools` capability —
  check with `docker exec ollama ollama show <model>`. `qwen2.5:*`,
  `llama3.1:8b` and `mistral` qualify; `qwen:0.5b` (Qwen 1) does **not**.
- Change `WEBUI_SECRET_KEY` to a real random value before any non-local use:
  ```bash
  openssl rand -hex 32
  ```
- Persistent data lives in the `ollama_data` and `openwebui_data` named volumes
  (Mac variant: only `openwebui_data`; models live under `~/.ollama` on the host).
- To wipe everything:
  ```bash
  docker compose down -v
  # or
  docker compose -f docker-compose.mac.yml down -v
  ```

## Hugging Face User Access Token (`HF_TOKEN`)

The vLLM compose files download model weights from Hugging Face. Anonymous
downloads are rate-limited (you'll see "unauthenticated requests to the HF Hub"
warnings), and **gated repos** (e.g. `meta-llama/*`) fail outright without a
token. The Ollama files don't need one — Ollama pulls from its own registry.

Create a **read**-scoped token at <https://huggingface.co/settings/tokens>, then
supply it as an environment variable. Both vLLM compose files already declare
`HF_TOKEN: ${HF_TOKEN:-}`, so it is picked up automatically and stays empty (and
harmless) if unset. **Never hardcode the token in a compose file.**

Option 1 — `.env` beside the compose file (Compose reads it automatically):

```bash
cd docker
cp .env.example .env      # then edit .env and paste your token
chmod 600 .env
docker compose -f docker-compose.vllm.mac.yml up -d --build
```

`.env` / `.env.*` are gitignored (`.env.example` is the tracked, token-free
template) — keep it that way.

Option 2 — shell environment (nothing written to disk):

```bash
export HF_TOKEN=hf_xxxxxxxxxxxxxxxxxxxx
docker compose -f docker-compose.vllm.mac.yml up -d --build
```

For `docker-compose.vllm-metal.mac.yml` the weights are downloaded by the
**host** `vllm serve` process, not by a container, so the token must be exported
in that shell as well:

```bash
source ~/.venv-vllm-metal/bin/activate
export HF_TOKEN=hf_xxxxxxxxxxxxxxxxxxxx
vllm serve Qwen/Qwen2.5-1.5B-Instruct --host 0.0.0.0 --port 8000
```

Verify it was picked up (should print your username, not an error):

```bash
docker compose -f docker-compose.vllm.mac.yml exec vllm \
  python3 -c "import os,urllib.request as u; r=u.Request('https://huggingface.co/api/whoami-v2', headers={'Authorization':'Bearer '+os.environ['HF_TOKEN']}); print(u.urlopen(r).read().decode())"
```

If a token leaks, revoke it immediately in the same HF settings page.

## Model lifecycle (pull vs. load vs. keep-alive)

Two different things happen with a model:

1. **Pull** — downloads the model files to disk. In the default compose this
   runs inside the `ollama` container's startup script (`ollama pull <model>`).
   Quick after the first time because files are cached on the `ollama_data`
   volume (or `~/.ollama` on Mac).
2. **Load** — maps the weights into RAM/VRAM ready to generate tokens. Ollama
   does this **lazily** on the first `/api/generate` or `/api/chat` request, so
   that first request is slow ("cold start"). After `OLLAMA_KEEP_ALIVE` minutes
   of idleness it unloads them again.

This project pre-warms things so chats are instant:

- `OLLAMA_KEEP_ALIVE: "-1"` on the `ollama` service (or set on host Ollama for
  the Mac variant) → once loaded, stay loaded.
- `PRELOAD_MODEL: "qwen2.5:0.5b"` → after pulling, the startup script sends a tiny
  generate request to force-load the model. A `/tmp/models-ready` flag file is
  then created; the healthcheck requires that flag, so Open-WebUI (which waits
  on `service_healthy`) only starts after the model is resident in memory.

To skip warmup, set `PRELOAD_MODEL: ""`. To change which model gets warmed, set
it to any name from your `MODELS` list. To change keep-alive, set
`OLLAMA_KEEP_ALIVE` (e.g. `"30m"`, `"0"`, `"-1"`).

For the **Mac** variant, the host Ollama must also be started with keep-alive,
e.g.:

```bash
OLLAMA_KEEP_ALIVE=-1 OLLAMA_HOST=0.0.0.0:11434 ollama serve
```

