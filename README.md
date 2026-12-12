# ПР №15 — Kubernetes и GitOps

Кобзев Егор Максимович, ЭФБО-03-24.

Локальный кластер `devops15` на macOS ARM64: k3d 5.9.0, K3s
`v1.35.9-k3s1`, Nginx `1.31.10-alpine`, Argo CD `v3.6.1`.
Docker Desktop предоставляет Linux Engine; Ubuntu VM для этой работы не используется.

## Структура

- `k8s/deployment.yml` — две реплики Nginx, readinessProbe, requests/limits.
- `k8s/service.yml` — ClusterIP Service на порту 80.
- `argocd/application.yml` — источник `main:k8s`, auto-sync и selfHeal,
  без автоматического удаления ресурсов (`prune: false`).

Git → Argo CD → Kubernetes API → Deployment → ReplicaSet → Pod.
Service выбирает готовые Pod по метке `app: demo-web`.

После подключения Argo CD изменения приложения выполняются через Git.
Ручное `kubectl scale` используется только для учебной проверки self-heal.

## Повторный запуск сохранённого окружения

Запустить Docker Desktop и затем:

```bash
k3d cluster start devops15
kubectl config use-context k3d-devops15
kubectl --context k3d-devops15 get nodes
kubectl --context k3d-devops15 -n argocd get pods
kubectl --context k3d-devops15 -n devops-demo get deploy,pods,svc
```

В двух отдельных терминалах:

```bash
kubectl --context k3d-devops15 -n devops-demo port-forward --address 127.0.0.1 svc/demo-web 8080:80
```

```bash
kubectl --context k3d-devops15 -n argocd port-forward --address 127.0.0.1 svc/argocd-server 8081:443
```

Приложение: http://127.0.0.1:8080/ . Argo CD: https://127.0.0.1:8081/ .
После RollingUpdate старый port-forward может завершиться — запустить его заново.
Пароль Argo CD, kubeconfig и Secrets не публикуются.

Завершение: остановить оба port-forward (`Ctrl+C`), затем
`k3d cluster stop devops15`. Кластер сохранить для КР №4, не удалять.
