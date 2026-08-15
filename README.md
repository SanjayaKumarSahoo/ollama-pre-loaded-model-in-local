# Ollama Stack — Local LLM Serving

Self-hosted [Ollama](https://ollama.com) + [Open-WebUI](https://github.com/open-webui/open-webui),
with models pulled and pre-warmed at startup so the first chat is instant.

Two deployment flavours:

| Folder | Use it for | Docs |
|---|---|---|
| [`docker/`](docker/) | Laptop / server via Docker Compose (incl. a Mac variant that runs Ollama natively for Metal GPU, and vLLM variants) | [docker/README.md](docker/README.md) |
| [`kubernetes/`](kubernetes/) | minikube / local Kubernetes cluster (namespace `ollama`) | [kubernetes/README.md](kubernetes/README.md) |

## Quick start

**Docker (Linux / CPU):**
```bash
cd docker && docker compose up -d && open http://localhost:3000
```

**Docker (macOS, GPU via native Ollama):**
```bash
OLLAMA_KEEP_ALIVE=-1 OLLAMA_HOST=0.0.0.0:11434 ollama serve   # on the host
cd docker && docker compose -f docker-compose.mac.yml up -d
```

**Kubernetes (minikube):**
```bash
cd kubernetes
kubectl apply -k .
minikube service open-webui -n ollama
```

## Endpoints

| Where you are | Ollama API | Open-WebUI |
|---|---|---|
| Docker Compose (host) | `http://localhost:11434` | `http://localhost:3000` |
| Inside the cluster, namespace `ollama` | `http://ollama:11434` | `http://open-webui:8080` |
| Inside the cluster, any namespace | `http://ollama.ollama.svc.cluster.local:11434` | — |
| Your Mac, against minikube | `http://localhost:11434` after `kubectl -n ollama port-forward svc/ollama 11434:11434` | `minikube service open-webui -n ollama` (NodePort `30300`) |

Ollama exposes both its native API (`/api/chat`, `/api/generate`, `/api/tags`)
and an **OpenAI-compatible** API under `/v1` (`/v1/chat/completions`,
`/v1/models`). OpenAI clients require an API key — send any non-empty string
(e.g. `ollama`); Ollama ignores it.

## Connecting an agent framework

Agent frameworks (BeeAI Agent Stack, LangChain, LlamaIndex, …) usually want the
OpenAI-compatible base URL:

```
Base URL: http://ollama.ollama.svc.cluster.local:11434/v1    # in-cluster
Base URL: http://localhost:11434/v1                          # port-forwarded / Docker
API key:  ollama                                             # any non-empty value
Model:    qwen2.5:0.5b
```

Verify:

```bash
curl -s http://localhost:11434/v1/models | jq '.data[].id'
```

### Tool calling requires a tool-capable model

Agents that call tools/functions only work with models whose Ollama manifest
advertises the `tools` capability. Check before wiring one up:

```bash
kubectl exec -n ollama deploy/ollama -- ollama show qwen2.5:0.5b
# Capabilities: completion, tools
```

- ❌ `qwen:0.5b` (Qwen 1) — `completion` only, **no tools**. Agent stacks fail with
  "does not support tools".
- ✅ `qwen2.5:0.5b`, `qwen2.5:1.5b`, `qwen2.5:3b`, `llama3.1:8b`, `mistral` — tool-capable.

0.5B models technically support tools but are unreliable at choosing and
formatting calls; prefer `qwen2.5:3b` or larger if the agent misbehaves.

## Changing models

Models are declared once per flavour and require a restart to take effect:

| Flavour | File | Keys |
|---|---|---|
| Docker | `docker/docker-compose.yml` (or `.mac.yml`) | `MODELS`, `PRELOAD_MODEL` |
| Kubernetes | `kubernetes/01-ollama-configmap.yaml` | `MODELS`, `PRELOAD_MODEL` |

```bash
# Docker
docker compose up -d --force-recreate ollama

# Kubernetes
kubectl apply -k kubernetes/ && kubectl -n ollama rollout restart deploy/ollama
```

`MODELS` is a comma-separated pull list; `PRELOAD_MODEL` is the one loaded into
RAM at startup (leave empty to skip warmup). Keep `nomic-embed-text` in the list
— Open-WebUI uses it for RAG embeddings.

## Notes

- **Secrets.** The Kubernetes `WEBUI_SECRET_KEY` Secret is deliberately excluded
  from `kustomization.yaml` — create it yourself before `kubectl apply -k .`
  (see [kubernetes/README.md](kubernetes/README.md)). For Docker, replace the
  placeholder in the compose file: `openssl rand -hex 32`.
- **Resizing PVCs.** minikube's `standard` StorageClass cannot expand a bound
  PVC. Changing a PVC size on an existing cluster requires deleting the PVC
  (Ollama re-pulls its models on the next start).
- **No GPU on minikube/macOS.** Docker Desktop and minikube on macOS cannot
  reach Metal/MPS, so those paths are CPU-only — keep models small. Use
  `docker/docker-compose.mac.yml` (native host Ollama) for GPU on a Mac.
- **Image pulls.** On networks with TLS interception, minikube may fail to pull
  images directly. Pull with host Docker and `minikube image load` instead — see
  [kubernetes/README.md](kubernetes/README.md).
- **Keep-alive.** `OLLAMA_KEEP_ALIVE: "-1"` keeps loaded models resident
  forever; set `"30m"` or `"0"` to reclaim memory.
- **Hugging Face token.** Only the vLLM compose files need one (`HF_TOKEN`),
  for gated or rate-limited weight downloads. Pass it via `docker/.env` or your
  shell — never commit it. See [docker/README.md](docker/README.md#hugging-face-user-access-token-hf_token).
