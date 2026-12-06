# Локальный Ingress + TLS на kubeadm

Сценарий использует одноузловой kubeadm-кластер из [основной инструкции](../kubeadm/README.md) и Traefik как Ingress Controller. В отличие от kind, здесь нет Docker hostPort mappings: Traefik публикуется через NodePort, а доступ с компьютера выполняется по IP-адресу Ubuntu VM.

Используем NodePort HTTP `30081` и HTTPS `30443`.

> Все команды предназначены только для локального учебного кластера. Перед выполнением проверь текущий kubectl context. Не выполняй команды на рабочем или shared-кластере.

## Prerequisites

- kubeadm-кластер создан и Node находится в состоянии Ready;
- kubectl подключён к учебному кластеру;
- Helm 3 и OpenSSL установлены;
- репозиторий клонирован локально;
- VM доступна по IP-адресу из среды, где запускается curl или браузер.

Из корня репозитория проверь контекст:

```bash
kubectl config current-context
kubectl get nodes -o wide
```

Продолжай только если видишь свой учебный kubeadm-кластер.

## 1. Установить Traefik

Используем официальный Helm chart Traefik, зафиксированный на версии `42.4.1`. Он устанавливает IngressClass `traefik` и Kubernetes Ingress provider.

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update

helm upgrade --install traefik traefik/traefik \
  --version 42.4.1 \
  --namespace traefik \
  --create-namespace \
  --values setup/ingress/traefik-values.yaml \
  --wait \
  --timeout 5m
```

Проверь, что контроллер готов, Service получил NodePort, а IngressClass существует:

```bash
kubectl rollout status deployment/traefik -n traefik
kubectl get pods,svc -n traefik -o wide
kubectl get ingressclass
```

Ожидаемые NodePort: HTTP `30081`, HTTPS `30443`.

## 2. Создать backend

```bash
kubectl apply -f Manifests/ingress/namespace.yaml
kubectl apply -f Manifests/ingress/deployment.yaml
kubectl apply -f Manifests/ingress/service.yaml

kubectl rollout status deployment/web -n lab-p1-ingress
kubectl get pods,svc -n lab-p1-ingress -o wide
kubectl get endpointslice -n lab-p1-ingress
```

## 3. Создать временный self-signed сертификат

Сертификат и приватный ключ создаются локально, вне репозитория. SAN должен содержать DNS-имя `app.lab.test`.

```bash
mkdir -p .local-tls
openssl req -x509 -nodes -days 2 -newkey rsa:2048 \
  -keyout .local-tls/app.lab.test.key \
  -out .local-tls/app.lab.test.crt \
  -subj "/CN=app.lab.test" \
  -addext "subjectAltName=DNS:app.lab.test"

kubectl create secret tls app-tls \
  -n lab-p1-ingress \
  --cert=.local-tls/app.lab.test.crt \
  --key=.local-tls/app.lab.test.key \
  --dry-run=client -o yaml \
  | kubectl apply -f -
```

Не добавляй приватный ключ, сертификат или Secret в Git.

## 4. Создать Ingress

```bash
kubectl apply -f Manifests/ingress/ingress.yaml
kubectl get ingress -n lab-p1-ingress -o wide
kubectl describe ingress web -n lab-p1-ingress
```

## 5. Проверить HTTP и HTTPS

Узнай IP VM командой `ip -br -4 address` на самой VM. Подставь его вместо `<VM_IP>`.

```bash
curl --resolve app.lab.test:30081:<VM_IP> http://app.lab.test:30081/
curl --resolve app.lab.test:30443:<VM_IP> -k https://app.lab.test:30443/
```

Флаг `-k` отключает проверку доверия сертификату; используй его только для этого self-signed учебного примера.

Если хочешь открыть сайт в браузере, добавь в hosts-файл компьютера строку с IP VM и именем `app.lab.test`, затем открой адрес с соответствующим портом. Браузер будет предупреждать о self-signed сертификате — это ожидаемо.

## Диагностика

| Симптом | Что проверить |
|---|---|
| Connection refused | IP VM, firewall, NodePort Service, Pod readiness |
| 404 | IngressClass, Host, path, Traefik logs |
| 502/503 | Service port, EndpointSlice, backend readiness |
| TLS error | Secret в правильном namespace, тип `kubernetes.io/tls`, key/cert, SAN и срок действия |
| Ingress не подхвачен | `kubectl describe ingress`, `kubectl get ingressclass`, Traefik logs |

Команды диагностики:

```bash
kubectl get ingress -n lab-p1-ingress -o yaml
kubectl get ingressclass
kubectl get svc -n traefik
kubectl get pods -n traefik -o wide
kubectl logs deployment/traefik -n traefik --tail=100
kubectl get endpointslice -n lab-p1-ingress
```

## Cleanup

```bash
kubectl delete -f Manifests/ingress/ingress.yaml
kubectl delete namespace lab-p1-ingress
helm uninstall traefik -n traefik
kubectl delete namespace traefik
rm -rf .local-tls
```

Команды удаления необратимы для соответствующих ресурсов. Удаление namespace удаляет все ресурсы внутри него.

## References

- [Traefik official Helm chart](https://github.com/traefik/traefik-helm-chart)
- [Traefik Kubernetes Ingress provider](https://doc.traefik.io/traefik/routing/providers/kubernetes-ingress/)
- [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes TLS Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#tls-secrets)
