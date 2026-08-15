# Ollama + Open-WebUI on Kubernetes

Kubernetes port of `docker/docker-compose.yml`, tuned for **minikube / local
clusters**. Ollama pulls and warms its models on startup and only reports ready
afterwards, so Open-WebUI never comes up pointing at a cold model.

## Files

| File | What it is |
|---|---|
| `00-namespace.yaml` | `ollama` namespace |
| `01-ollama-configmap.yaml` | Ollama settings (`MODELS`, `PRELOAD_MODEL`, keep-alive) + startup script |
| `02-ollama-pvc.yaml` | 20Gi PVC for model weights (`/root/.ollama`) |
| `03-ollama-deployment.yaml` | Ollama server, probes gated on "models ready" |
| `04-ollama-service.yaml` | `ollama:11434` (ClusterIP) |
| `05-open-webui-secret.yaml` | `WEBUI_SECRET_KEY` — commented-out example, create the real Secret yourself |
| `06-open-webui-configmap.yaml` | Open-WebUI settings (points at `http://ollama:11434`) |
| `07-open-webui-pvc.yaml` | 5Gi PVC for chats/users/uploads |
| `08-open-webui-deployment.yaml` | Open-WebUI + init container that waits for Ollama |
| `09-open-webui-service.yaml` | NodePort `30300` → `8080` |
| `10-open-webui-ingress.yaml` | Optional Ingress (`ollama.local`), not in kustomization |
| `kustomization.yaml` | Applies everything except the Secret and the Ingress |

## Deploy

```bash
minikube start --cpus 4 --memory 8192 --disk-size 40g

# This machine's minikube can hit TLS interception when pulling from external
# registries, so load the images from the host Docker daemon first.
docker pull ollama/ollama:latest
docker pull ghcr.io/open-webui/open-webui:main
minikube image load ollama/ollama:latest
minikube image load ghcr.io/open-webui/open-webui:main

# The Secret is NOT part of the kustomization, so create it first with a real
# random key (it is only needed before open-webui starts).
kubectl apply -f 00-namespace.yaml
kubectl -n ollama create secret generic open-webui-secret \
  --from-literal=WEBUI_SECRET_KEY="$(openssl rand -hex 32)" \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl apply -k .
```

> `05-open-webui-secret.yaml` is fully commented out — it exists only to show the
> Secret's shape. Open-WebUI will not start until the real Secret exists.

Watch the first boot (model downloads can take many minutes):

```bash
kubectl -n ollama logs -f deploy/ollama
kubectl -n ollama get pods -w
```

Open the UI:

```bash
minikube service open-webui -n ollama
```

## Common tasks

Change models — edit `MODELS` / `PRELOAD_MODEL` in `01-ollama-configmap.yaml`,
then roll the pod (env comes from the ConfigMap, so a restart is required):

```bash
kubectl apply -k .
kubectl -n ollama rollout restart deploy/ollama
```

Reach the Ollama API from your laptop:

```bash
kubectl -n ollama port-forward svc/ollama 11434:11434
curl http://localhost:11434/api/tags          # native API
curl http://localhost:11434/v1/models         # OpenAI-compatible API
```

From another namespace in the cluster, use
`http://ollama.ollama.svc.cluster.local:11434` (add `/v1` for OpenAI clients;
any non-empty API key works).

Check whether a model can do tool/function calling before pointing an agent
framework at it:

```bash
kubectl -n ollama exec deploy/ollama -- ollama show qwen2.5:0.5b
# Capabilities: completion, tools
```

`qwen:0.5b` (Qwen 1) reports `completion` only — agent stacks reject it with
"does not support tools". Use `qwen2.5:*`, `llama3.1:8b` or `mistral` instead.

Tear down (keeps nothing — PVCs are deleted with the namespace):

```bash
kubectl delete -k .
```

## Notes

- **Sizing.** `03-ollama-deployment.yaml` limits Ollama to 8Gi/4 CPU. An 8B
  model needs roughly 6–8Gi, so raise both the limit and the minikube VM size
  before switching to a bigger model. The model PVC is 20Gi; note that
  minikube's `standard` StorageClass is **not** expandable, so changing a PVC
  size after it is bound requires deleting the PVC (models are re-pulled).
- **No GPU.** minikube on macOS cannot use Metal/MPS, so this is CPU-only —
  keep models small. For GPU-backed Ollama on a Mac, use
  `docker/docker-compose.mac.yml` (native host Ollama) instead.
- **Single replica.** Both PVCs are `ReadWriteOnce` and the Deployments use the
  `Recreate` strategy; don't scale these past one replica without switching to
  RWX storage.
- **RAG embeddings.** Open-WebUI is configured to embed via Ollama using
  `nomic-embed-text`; keep that model in the `MODELS` list or change
  `RAG_EMBEDDING_MODEL` in `06-open-webui-configmap.yaml`.
