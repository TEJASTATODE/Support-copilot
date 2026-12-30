# Kubernetes manifests (local dev)

Targets a local cluster (Docker Desktop's built-in Kubernetes is assumed;
notes for minikube/kind are below). Mirrors `docker-compose.yml` 1:1 —
same 6 services, same service-name-based hostnames.

## 1. Build the images locally

```powershell
docker build -t support-copilot-api:local      -f backend/Dockerfile backend
docker build -t support-copilot-worker:local   -f backend/Dockerfile.worker backend
docker build -t support-copilot-frontend:local -f frontend/Dockerfile frontend
```

- **Docker Desktop Kubernetes**: nothing else needed — it shares the same
  Docker image cache the CLI just built into.
- **minikube**: run `minikube image load support-copilot-api:local` (and
  the other two) after building, or build with
  `eval $(minikube docker-env)` active first.
- **kind**: run `kind load docker-image support-copilot-api:local` (and
  the other two) after building.

## 2. Create the namespace and secret

```powershell
kubectl apply -f k8s/00-namespace.yaml
kubectl create secret generic app-secrets `
  --from-env-file=.env `
  -n support-copilot
```

This reads your existing (gitignored) `.env` directly — nothing secret
gets written into a tracked file. If you change `.env` later, recreate it:

```powershell
kubectl delete secret app-secrets -n support-copilot
kubectl create secret generic app-secrets --from-env-file=.env -n support-copilot
```

`app-secrets` must contain at least: `POSTGRES_USER`, `POSTGRES_PASSWORD`,
`POSTGRES_DB`, `OPENAI_API_KEY`, `JWT_SECRET`, `ADMIN_USERNAME`,
`ADMIN_PASSWORD`, `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`,
`NEXTAUTH_SECRET`, `SALT` — all present in `.env.example`.

## 3. Create the db-init ConfigMap

```powershell
kubectl create configmap db-init-sql `
  --from-file=init.sql=db/init.sql `
  -n support-copilot
```

## 4. Apply everything else

```powershell
kubectl apply -f k8s/01-configmap.yaml
kubectl apply -f k8s/02-db.yaml
kubectl apply -f k8s/03-redis.yaml
kubectl apply -f k8s/04-langfuse-db.yaml
kubectl apply -f k8s/05-langfuse.yaml
kubectl apply -f k8s/06-api.yaml
kubectl apply -f k8s/07-worker.yaml
kubectl apply -f k8s/08-frontend.yaml
```

## 5. Check status / access the app

```powershell
kubectl get pods -n support-copilot -w
```

`api` and `frontend` are `type: LoadBalancer`. Docker Desktop maps
LoadBalancer services straight to `localhost`, so once pods are `Running`:

- Frontend: http://localhost:5173
- API: http://localhost:8000
- Langfuse: `kubectl port-forward -n support-copilot svc/langfuse 3000:3000`

**minikube**: LoadBalancer services need `minikube tunnel` running in a
separate terminal, or use `kubectl port-forward` instead.

## Notes

- `db` and `langfuse-db` use PVCs (`pgdata`, `langfuse-pgdata`) so data
  survives pod restarts, same as the named volumes in compose.
- `redis` has no volume, matching compose (cache only, not persisted).
- `DATABASE_URL`/`REDIS_URL` for `api`/`worker` are built from the secret's
  `POSTGRES_*` values plus the in-cluster service names (`db`, `redis`) —
  same pattern compose uses with its `environment:` overrides.
- Frontend calls the API at a hardcoded `http://localhost:8000` (see
  `frontend/src/pages/*.jsx` and `frontend/src/api/index.js`), which is why
  the `api` Service is exposed on the host rather than kept ClusterIP-only.
