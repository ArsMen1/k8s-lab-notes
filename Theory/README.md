# Theory

Теория сгруппирована по предметным областям, а не по тому, когда тема появилась в репозитории. Каталоги отвечают на вопрос «к какой области относится материал», а [learning path](00-foundations/learning-path.md) — «в каком порядке его изучать». Практические упражнения находятся в `Manifests/` и `labs/`; перед запуском манифестов читай README соответствующего каталога.

## Карта теории

| Раздел | Что входит |
|---|---|
| [00-foundations](00-foundations/README.md) | Архитектура и базовые объекты Kubernetes, API groups, Namespace, labels/selectors, annotations, глоссарий и учебный маршрут |
| [01-workloads](01-workloads/README.md) | Pod, Deployment, ReplicaSet, DaemonSet, StatefulSet, Job/CronJob, probes, lifecycle и rollout |
| [02-networking](02-networking/README.md) | Service, EndpointSlice, DNS/CoreDNS, Ingress, Gateway API, CNI/Calico, NetworkPolicy |
| [03-configuration](03-configuration/README.md) | ConfigMap, Secret, переменные окружения, 12-factor и Spring Config Server |
| [04-scheduling-and-resources](04-scheduling-and-resources/README.md) | Scheduler, taints/tolerations, affinity, requests/limits, QoS, eviction, capacity и performance |
| [05-storage](05-storage/README.md) | Volumes, PV/PVC, StorageClass, CSI, topology, Linux filesystem, permissions, snapshots, backup/restore и troubleshooting |
| [06-security-and-identity](06-security-and-identity/README.md) | Authentication/authorization, RBAC, ServiceAccounts, LDAP/AD, OIDC, Dex/Keycloak, сертификаты и rotation |
| [07-cluster-operations](07-cluster-operations/README.md) | kubectl, etcd, kubeadm, cluster lifecycle/upgrades, node maintenance, PDB и операционные инструменты |
| [08-extensibility-and-packaging](08-extensibility-and-packaging/README.md) | CRD, Custom Resources, schema, validation/defaulting, API lifecycle, controllers, operators и Helm |
| [09-observability](09-observability/README.md) | Metrics, logs, traces, Prometheus, Grafana, Alertmanager и incident workflow |
| [10-autoscaling-and-reliability](10-autoscaling-and-reliability/README.md) | HPA, metrics-server, scaling behavior и связь масштабирования с доступностью |

## Статус учебных треков

P0/P1 — статус учебных материалов и практики, а не отдельная классификация теории. Перемещение заметки не меняет её приоритет.

| Приоритет | Тема | Теория | Практика |
|---|---|---|---|
| P0 | Storage | [Storage track](05-storage/README.md) | [Manifests](../Manifests/storage/README.md) · [Troubleshooting](../labs/troubleshooting/README.md#node-и-storage-incidents) |
| P0 | Stateful workloads | [StatefulSet](01-workloads/statefulset.md) | [Manifests](../Manifests/statefulset/README.md) · [Rollout incident](../labs/troubleshooting/statefulset-rollout-stuck.md) |
| P0 | RBAC | [RBAC и ServiceAccounts](06-security-and-identity/rbac.md) | [Manifests](../Manifests/rbac/README.md) · [Forbidden lab](../labs/troubleshooting/rbac-forbidden.md) |
| P0 | Resources/QoS | [Resources and QoS](04-scheduling-and-resources/resources-and-qos.md) | [Manifests](../Manifests/resources/README.md) · [Fundamentals](../labs/fundamentals-p0/README.md) |
| P0 | DNS/CoreDNS | [DNS и CoreDNS](02-networking/dns-coredns.md) | [DNS failure lab](../labs/troubleshooting/dns-failure.md) |
| P0 | NetworkPolicy | [NetworkPolicy](02-networking/network-policy.md) | [Manifests](../Manifests/networkpolicy/README.md) · [NetworkPolicy lab](../labs/troubleshooting/networkpolicy-block.md) |
| P0 | Troubleshooting | [Production Support](../labs/production-support/README.md) | [P0 fundamentals](../labs/fundamentals-p0/README.md) · [Troubleshooting labs](../labs/troubleshooting/README.md) |
| P1 | Ingress/TLS | [Networking](02-networking/ingress-and-loadbalancer.md) · [Certificates](06-security-and-identity/certificates-in-k8s.md) | [Manifests](../Manifests/ingress/README.md) · [P1 labs](../labs/fundamentals-p1/README.md) |
| P1 | HPA | [HPA](10-autoscaling-and-reliability/hpa.md) | [Manifests](../Manifests/hpa/README.md) · [P1 labs](../labs/fundamentals-p1/README.md) |
| P1 | Observability | [Observability](09-observability/README.md) | [Manifests/runbook](../Manifests/observability/README.md) · [P1 labs](../labs/fundamentals-p1/README.md) |
| P1 | Identity & Access Management | [IAM](06-security-and-identity/README.md) | [Identity lab](../labs/identity-access/README.md) |
| P1 | Gateway API | [Gateway API](02-networking/gateway-api.md) | [404/503 troubleshooting](../labs/troubleshooting/gateway-api-404-503.md) |
| Дополнительно | Calico | [Calico track](02-networking/calico/README.md) | [NetworkPolicy manifests](../Manifests/networkpolicy/README.md) |

P0 означает, что теория, примеры манифестов и базовые лаборатории добавлены; их ещё нужно пройти в тестовом кластере. Для P1 Ingress Controller, metrics-server и Prometheus/Grafana stack остаются внешними prerequisites и не устанавливаются этим репозиторием автоматически. IAM требует отдельной среды LDAP/AD, Dex/Keycloak и OIDC issuer. Наличие заметки или манифеста не означает runtime-проверку.

## Как пользоваться

1. Изучи тему и выпиши вопросы.
2. Выполни соответствующую лабораторную работу.
3. Сверь фактическое состояние через `kubectl get`, `describe`, Events и logs.
4. Объясни причинно-следственную связь и безопасный способ проверки/исправления.

Начальная точка: [общий маршрут обучения](00-foundations/learning-path.md).
