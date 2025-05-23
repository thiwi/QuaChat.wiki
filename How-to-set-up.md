
# 🚀 How to Start Valiax with Kubernetes

This guide describes how to set up and run Valiax using Minikube and Kubernetes.

## 📁 Project Structure Overview

```
valiax/
├── additional_info.txt
├── backend/
├── CHANGELOG.md
├── ecommerce-init-1/
├── ecommerce-init-2/
├── frontend/
├── infra/
│   ├── argo-run-rules-workflow.yaml
│   ├── deployment.yml
│   ├── rule-runner-deployment.yaml
│   ├── rule-runner-service.yaml
│   ├── scripts/
│   │   ├── Dockerfile
│   │   └── list_due_rules.py
│   ├── start-minikube.sh
│   └── stop-minikube.sh
├── LICENSE
├── llm_service/
├── node_modules/
├── package-lock.json
├── package.json
├── README.md
├── run_tests.sh
└── worker/
    ├── runner/
    │   ├── Dockerfile
    │   ├── requirements.txt
    │   └── run-rules.py
```

## 🛠️ Prerequisites

- Docker
- Minikube
- kubectl
- Python 3.10+
- Git

## ⏱️ Start the Cluster

1. Open a terminal and navigate to the `infra` folder.
2. Run the following command:

```bash
./start-minikube.sh
```

This script:
- Deletes and restarts Minikube with Docker driver.
- Builds and loads all necessary images into Minikube.
- Applies Argo Workflows controller.
- Applies all deployments and services.
- Starts port forwarding for the backend on `localhost:8000`.

> ⚠️ Note: The `frontend` and `llm_service` builds are currently commented out in `start-minikube.sh`. Uncomment them if you want to include them in the setup.

## ✅ Verify the Setup

To check that everything is running:

```bash
kubectl get pods -A
kubectl get svc -A
argo list -n argo
```

The `argo` namespace should show the scheduled workflows and their statuses.

## 🛑 Stop the Cluster

To gracefully shut down the Valiax environment:

```bash
./stop-minikube.sh
```

This stops port forwarding and deletes the Minikube cluster.

---

For more details visit [https://valiax.eu](https://valiax.eu) or check out the repository: [github.com/thiwi/valiax](https://github.com/thiwi/valiax)
