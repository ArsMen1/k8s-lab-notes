# Theory

Теория сгруппирована по предметным областям, а не по тому, когда тема появилась в репозитории. Каталоги отвечают на вопрос «к какой области относится материал», а [learning path](00-foundations/learning-path.md) — «в каком порядке его изучать». Практические упражнения находятся в `Manifests/` и `labs/`; перед запуском манифестов читай README соответствующего каталога.

Если нужно понять, какие вопросы ещё не закрыты и куда развивать конспект, начни с [открытых вопросов](00-foundations/roadmap-questions.md).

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

## Развитие конспекта и открытые вопросы

Этот раздел помогает понять, что уже раскрыто в материалах и какие вопросы ещё требуют исследования или практической проверки. Это ориентир для дальнейшего развития репозитория, а не отметка личного прогресса.

- **[Открытые вопросы и направления развития](00-foundations/roadmap-questions.md)** — список вопросов, по которым можно находить пробелы, углублять теорию и планировать следующие улучшения.
- **[Основной маршрут обучения](00-foundations/learning-path.md)** — последовательность изучения тем и перехода от теории к практике.

## Как пользоваться

1. Изучи тему и выпиши вопросы.
2. Выполни соответствующую лабораторную работу.
3. Сверь фактическое состояние через `kubectl get`, `describe`, Events и logs.
4. Объясни причинно-следственную связь и безопасный способ проверки/исправления.

Начальная точка: [общий маршрут обучения](00-foundations/learning-path.md).
