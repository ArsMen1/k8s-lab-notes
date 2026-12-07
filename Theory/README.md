# Theory

Теория сгруппирована по темам. Практические упражнения находятся в `Manifests/` и `labs/`; перед запуском манифестов читай README соответствующего каталога.

| Трек | Содержание |
|---|---|
| `00-overview` | Основы Kubernetes, [глоссарий](00-overview/glossary-core-objects.md), базовые объекты, [learning path](00-overview/learning-path.md), открытые вопросы |
| `01-workloads` | Pod, Deployment, ReplicaSet, DaemonSet, [Job и CronJob](01-workloads/job-and-cronjob.md), probes, rolling update |
| `02-networking` | Service, EndpointSlice, типы Service, путь трафика, Ingress, [Gateway API](02-networking/gateway-api.md), [API groups](02-networking/api-groups.md), [Calico](02-networking/calico/README.md) |
| `03-scheduling` | Scheduler, taints, tolerations, affinity |
| `04-config` | ConfigMap, Secret, двенадцатифакторное приложение, Spring Config Server |
| `05-operations` | [Введение в kubectl для начинающих](05-operations/kubectl-basics.md), устройство клиента, диагностика, [шпаргалка kubectl](05-operations/cheatsheet.md), [Ansible: мониторинг и troubleshooting](05-operations/ansible-troubleshooting.md), порядок применения манифестов |
| `06-organization` | Namespace, labels, selectors, [annotations](06-organization/annotations-explained.md), [certificates](06-organization/certificates-in-k8s.md), [cert-manager](06-organization/cert-manager-explained.md), [rotation](06-organization/certificate-rotation.md) |
| `07-crd` | CRD и CR, OpenAPI Schema, validation/defaulting, API lifecycle, controllers, operators, Helm |
| `08-cluster-admin` | kubeadm bootstrap, managed vs self-hosted, cluster upgrade, PDB |
| `09–16` | Storage, StatefulSet, RBAC, Resources/QoS, DNS/CoreDNS, NetworkPolicy, HPA, Observability |
| `17-identity-access` | LDAP, Active Directory, OIDC, Dex, Keycloak, Kubernetes authentication и RBAC integration |

## Статус учебных треков

| Приоритет | Тема | Материалы |
|---|---|---|
| P0 | Storage: PV/PVC/StorageClass/CSI | [Обзор и маршрут](09-storage/README.md) · [Volumes](09-storage/volumes.md) · [PV/PVC](09-storage/persistent-volumes.md) · [StorageClass](09-storage/storage-classes.md) · [Topology](09-storage/volume-binding-topology.md) · [CSI](09-storage/csi-architecture.md) · [Linux/filesystem](09-storage/filesystem-linux.md) · [Permissions](09-storage/permissions.md) · [Resize/reclaim](09-storage/expansion-and-reclaim.md) · [Snapshot/backup](09-storage/snapshots-backup-restore.md) · [Performance](09-storage/storage-performance.md) · [Cloud](09-storage/cloud-storage.md) · [Troubleshooting](09-storage/troubleshooting.md) · [Манифесты](../Manifests/storage/README.md) · [Labs](../labs/troubleshooting/README.md#node-и-storage-incidents) |
| P0 | StatefulSet | [Теория](10-statefulset/README.md) · [Манифесты](../Manifests/statefulset/README.md) · [P0 fundamentals](../labs/fundamentals-p0/README.md) · [rollout troubleshooting](../labs/troubleshooting/statefulset-rollout-stuck.md) |
| P0 | RBAC и ServiceAccounts | [Теория](11-rbac/README.md) · [Манифесты](../Manifests/rbac/README.md) · [Лаборатории](../labs/fundamentals-p0/README.md) |
| P0 | Resources/QoS/Eviction | [Теория](12-resources-qos/README.md) · [CPU throttling](12-resources-qos/cpu-throttling.md) · [Memory accounting](12-resources-qos/memory-accounting.md) · [Node Capacity/Allocatable](12-resources-qos/node-capacity-allocatable.md) · [Disk I/O](12-resources-qos/disk-io-performance.md) · [Performance troubleshooting](12-resources-qos/performance-troubleshooting-normal-resources.md) · [JVM Heap/GC/STW](12-resources-qos/jvm-heap-gc-stw.md) · [Thread dumps/Deadlocks](12-resources-qos/thread-dumps-deadlocks.md) · [Манифесты](../Manifests/resources/README.md) · [Лаборатории](../labs/fundamentals-p0/README.md) |
| P0 | DNS/CoreDNS | [Теория](13-dns-coredns/README.md) · [Лаборатории](../labs/fundamentals-p0/README.md) |
| P0 | NetworkPolicy | [Теория](14-networkpolicy/README.md) · [Манифесты](../Manifests/networkpolicy/README.md) · [Лаборатории](../labs/fundamentals-p0/README.md) |
| P1 | Ingress/TLS | [Теория](02-networking/ingress-and-loadbalancer.md) · [Манифесты](../Manifests/ingress/README.md) · [Лаборатории](../labs/fundamentals-p1/README.md) |
| P1 | HPA/metrics | [Теория](15-hpa/README.md) · [Манифесты](../Manifests/hpa/README.md) · [Лаборатории](../labs/fundamentals-p1/README.md) |
| P1 | Observability | [Теория](16-observability/README.md) · [Runbook](../Manifests/observability/README.md) · [Лаборатории](../labs/fundamentals-p1/README.md) |
| P1 | Identity & Access Management | [Обзор](17-identity-access/README.md) · [LDAP/AD](17-identity-access/ldap-active-directory.md) · [OIDC](17-identity-access/oidc-kubernetes.md) · [Dex/Keycloak](17-identity-access/dex-keycloak.md) · [Лаборатория](../labs/identity-access/README.md) |
| P0 | Troubleshooting | [Production Support](../labs/production-support/README.md) · [P0 fundamentals](../labs/fundamentals-p0/README.md) · [standalone troubleshooting labs](../labs/troubleshooting/README.md) |

P0 означает, что теория, примеры манифестов и базовые лаборатории добавлены; их ещё нужно пройти в тестовом кластере. Для P1 добавлены theory, manifests/runbooks и лаборатории; Ingress Controller, metrics-server и Prometheus/Grafana stack остаются внешними prerequisites и не устанавливаются этим репозиторием автоматически. IAM-заметка и диагностическая лаборатория добавлены как учебные материалы; реальный LDAP/AD, Dex/Keycloak и OIDC issuer требуют отдельной среды и не разворачиваются этим репозиторием. Ни один из этих стендов не считается runtime-проверенным.

## Как пользоваться

- Сначала прочитай заметку и выпиши вопросы.
- Затем выполни соответствующую лабораторную работу.
- Проверь фактическое состояние через `kubectl get`, `describe`, `events`, `logs`.
- Не считай тему освоенной, пока не можешь объяснить причинно-следственную связь и диагностировать типовую поломку.

Начальная точка: [общий маршрут обучения](00-overview/learning-path.md).

| P1 | Gateway API | [Теория](02-networking/gateway-api.md) · [Troubleshooting lab: 404/503](../labs/troubleshooting/gateway-api-404-503.md) · [Официальная документация](https://gateway-api.sigs.k8s.io/docs/introduction/) |
| Дополнительно | Calico | [Обзор и маршрут изучения](02-networking/calico/README.md) · Архитектура, routing, IPAM, policy и troubleshooting |
