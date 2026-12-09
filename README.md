# K8s Lab Notes

Конспект Kubernetes и лаборатория диагностики. Теория объясняет устройство кластера, манифесты показывают декларативное состояние, а Labs учит расследовать неисправности по симптомам.

## С чего начать

1. [Проверка уровня](labs/00-level-check.md).
2. [Первая неделя инцидентов](labs/incidents.md) — сначала расследуй, затем открывай разборы в `labs/debrief/`.
3. [P0 Fundamentals](labs/fundamentals-p0/README.md) — Storage, StatefulSet, RBAC, QoS, DNS и NetworkPolicy.
4. [P1 labs](labs/fundamentals-p1/README.md) — Ingress/TLS, HPA и Observability.
5. [Identity & Access Management](Theory/06-security-and-identity/README.md) — LDAP, Active Directory, OIDC, Dex, Keycloak и Kubernetes RBAC.
6. [Production Support практикум](labs/production-support/README.md) — диагностика типовых инцидентов.
7. [Отдельные troubleshooting labs](labs/troubleshooting/README.md) — Node NotReady, DiskPressure, FailedMount, ImagePullBackOff.
8. [Лаборатория Identity & Access](labs/identity-access/README.md) — 401, 403, LDAP и OIDC troubleshooting.
9. [Основной маршрут обучения](Theory/00-foundations/learning-path.md) — последовательность изучения тем.
10. [Открытые вопросы и дальнейшее развитие конспекта](Theory/00-foundations/roadmap-questions.md) — что ещё нужно исследовать, уточнить или дополнить.
11. Если интересует конкретная тема — смотри [карту теории](Theory/README.md).

## Структура

- `Theory/00-foundations/` — основы Kubernetes, API groups, Namespace, labels/selectors/annotations, глоссарий и маршрут обучения.
- `Theory/01-workloads/` — Pod, Deployment, ReplicaSet, DaemonSet, StatefulSet, Job/CronJob, probes и rollout.
- `Theory/02-networking/` — Service, EndpointSlice, DNS/CoreDNS, Ingress, Gateway API, CNI/Calico и NetworkPolicy.
- `Theory/03-configuration/` — ConfigMap, Secret, 12-factor и Spring Config Server.
- `Theory/04-scheduling-and-resources/` — Scheduler, placement constraints, requests/limits, QoS, eviction и производительность ресурсов.
- `Theory/05-storage/` — Volumes, PV/PVC, StorageClass, CSI, topology, Linux filesystem, snapshots, performance и troubleshooting.
- `Theory/06-security-and-identity/` — RBAC, ServiceAccounts, LDAP/AD, OIDC, Dex/Keycloak и сертификаты.
- `Theory/07-cluster-operations/` — kubectl, etcd, kubeadm, cluster lifecycle/upgrades, node maintenance и PDB.
- `Theory/08-extensibility-and-packaging/` — CRD, Custom Resources, schema, API lifecycle, controllers, operators и Helm.
- `Theory/09-observability/` — metrics, logs, traces, Prometheus, Grafana и alerting.
- `Theory/10-autoscaling-and-reliability/` — HPA, metrics и поведение масштабирования.

- `Manifests/` — учебные рабочие и намеренно сломанные Kubernetes-манифесты.
- `labs/` — проверка знаний, сценарии инцидентов, разборы и Production Support runbooks.

## Локальная лаборатория (kubeadm + WSL2)

Основной маршрут для Windows — **одноузловой kubeadm-кластер непосредственно в существующем WSL2 Ubuntu**. Отдельная Ubuntu VM, Docker Desktop и kind для этого сценария не нужны.

Начни с [инструкции WSL2: подготовка и запуск Kubernetes внутри WSL](setup/wsl/README.md), затем используй [общую инструкцию kubeadm](setup/kubeadm/README.md). Важно: kubeadm внутри WSL2 — учебный, экспериментальный вариант, а не официально поддерживаемая production-конфигурация Kubernetes. Ограничения сети и изменение IP после перезапуска WSL могут влиять на кластер.

Для Ingress/TLS после запуска кластера используй [отдельную лабораторию](setup/ingress/README.md). Для сценариев, которым нужен полноценный Linux-хост, стабильный IP или несколько узлов, добавляй отдельную VM только по необходимости.

В `setup/terraform/` и `setup/pulumi/` остались прежние демонстрационные IaC-примеры, создающие kind-кластер через локальную команду. Они не нужны для основного kubeadm-маршрута.

## Ручное развёртывание манифестов в учебном кластере

Команды ниже предназначены для выделенного учебного кластера. Не выполняй их в production или shared-кластере без отдельного согласования.

```bash
git clone https://github.com/ArsMen1/k8s-lab-notes.git
cd k8s-lab-notes

kubectl apply -f Manifests/payments-api/namespace.yaml
kubectl apply -f Manifests/payments-api/configmap.yaml
kubectl apply -f Manifests/payments-api/secret.yaml
kubectl apply -f Manifests/payments-api/service.yaml
kubectl apply -f Manifests/payments-api/deployment.yaml

kubectl apply -f Manifests/config-server/namespace.yaml
kubectl apply -f Manifests/config-server/
kubectl apply -f Manifests/echo/namespace.yaml
kubectl apply -f Manifests/echo/

kubectl -n payments get deploy,rs,pods,svc
```

Не применяй `Manifests/` целиком: внутри есть намеренно сломанные сценарии и отдельные лаборатории CRD. Для каталогов приложений сначала создавай namespace отдельным файлом, затем применяй namespaced-ресурсы; порядок файлов при `kubectl apply -f <directory>/` не следует считать зависимостно-безопасным. Для `payments-api` намеренно перечислены отдельные файлы, чтобы не создавать необязательный NodePort автоматически. Соблюдай README конкретного упражнения.

Снаружи учебный NodePort создаётся отдельно и только если он действительно нужен:

```bash
kubectl apply -f Manifests/payments-api/service-nodeport.yaml
```

Порт 30080. NodePort открывает порт на адресах Node в пределах сетевой доступности кластера; это учебный способ доступа, а не универсальная рекомендация для production. Перед применением проверь, что порт свободен и кластер изолирован.

## Правила репозитория

1. Одна тема — одна заметка; связи между заметками оформляй wiki-ссылками.
2. В конце практической заметки фиксируй, что именно увидел в кластере.
3. В git храни манифесты и безопасные примеры. Не коммить реальные пароли, kubeconfig, приватные ключи и дампы.
4. Перед применением незнакомого каталога сначала читай README конкретного упражнения.

- `Theory/02-networking/gateway-api.md` — Gateway API: GatewayClass, Gateway, listeners, HTTPRoute и диагностика.
- `labs/troubleshooting/gateway-api-404-503.md` — практический runbook Gateway API 404/503.
