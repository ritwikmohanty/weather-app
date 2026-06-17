# weather-app

A small project for trying out a full CI/CD flow with **Jenkins** and **Kubernetes**: checkout, build, test, deploy.

## What's inside

| File | Purpose |
|------|---------|
| `weather.py` | Takes city temperatures and marks each city `ALERT` (≥ 40 °C) or `NORMAL` |
| `test_weather.py` | pytest test file |
| `Jenkinsfile` | Declarative pipeline: Checkout → Install deps → Build → Test → Deploy |
| `k8s/deployment.yaml` | Deployment with 3 replicas, `nginx:1.25` placeholder image, and a readiness probe |
| `k8s/service.yaml` | NodePort service that exposes the app on port `30081` |

## Run locally

```bash
python3 weather.py
python3 -m pytest test_weather.py -v
```

Sample output:

```
===== Regional Weather Status =====
Mumbai: NORMAL
Nagpur: ALERT
Pune: NORMAL
```

## Pipeline

Jenkins checks the repo for changes every minute (`pollSCM`). On each change it:

1. Installs pytest
2. Runs `weather.py` as the build step
3. Runs the test suite. If the tests fail, the pipeline stops and nothing is deployed
4. Applies the Kubernetes manifests and waits for the rollout to finish
5. Archives `weather.py` as a build artifact

The deploy stage needs `kubectl` on the Jenkins agent, configured for a cluster such as minikube or kind.

## Deploy manually

```bash
kubectl apply -f k8s/
kubectl rollout status deployment/weather-app
# open http://<node-ip>:30081
```
