# Открытые вопросы и направления развития

Этот файл — основной backlog содержания репозитория. Здесь остаются только вопросы, которые ещё не закрыты материалами Theory, Manifests и Labs.

Если вопрос уже получил достаточное теоретическое объяснение и практическую проверку, его нужно убрать отсюда. Если раскрыта только часть темы — формулируй конкретный оставшийся пробел, а не повторяй всю тему. Это не список выполненных работ и не личный учебный трек.

## Networking

- Как организовать внешний Service типа `LoadBalancer` в bare-metal кластере: как работает MetalLB, какие режимы объявления адресов существуют, как выбрать пул адресов и диагностировать Pending / отсутствие внешней доступности? Сейчас описаны общая роль LoadBalancer и зависимость от реализации, но нет полноценного материала и лаборатории по MetalLB. См. [типы Service](Theory/02-networking/service-types.md).
- Как устроен service mesh и какую задачу он решает поверх Kubernetes Networking: sidecar и ambient-модели, control plane/data plane, mTLS, traffic policy, telemetry и дополнительные операционные риски? Нужно объяснить границы между Service, Ingress/Gateway API и service mesh, не смешивая их ответственность.
- Что происходит с NetworkPolicy, если установленный CNI не поддерживает её enforcement? Как проверить возможности конкретного CNI и его версию, чем отличаются API-объект и фактическое применение правил, какие варианты есть при Flannel и комбинированных сетевых стеках? Базовая семантика NetworkPolicy уже описана; открыт именно разбор поддержки и реализации enforcement. См. [NetworkPolicy](Theory/02-networking/network-policy.md).

## Workloads и данные

- Как построить полноценное расследование неудачного Deployment rollout и безопасного rollback: зафиксировать revision и состояние ReplicaSet/Pod, определить, что уже попало в трафик, выбрать безопасное действие и проверить восстановление? Механика RollingUpdate и команды rollback уже описаны, но отдельного Kubernetes troubleshooting-сценария с evidence, root cause и verification пока не хватает. См. [Rolling Update и Rollback](Theory/01-workloads/rolling-update.md). Не путать с лабораторией частичного Ansible rollout: она посвящена другому механизму.
- Как обновлять StatefulSet с базой данных без простоя и потери данных? Нужны сценарии с quorum/leader, readiness и startup, порядком обновления, совместимостью версий, backup/restore и планом отката. Текущие материалы объясняют идентичность, PVC и порядок StatefulSet, а также диагностику застрявшего rollout, но не дают стратегии безопасного обновления самой БД. См. [StatefulSet](Theory/01-workloads/statefulset.md) и [лабораторию зависшего rollout](labs/troubleshooting/statefulset-rollout-stuck.md).
- Как обновлять базу данных, работающую вне Kubernetes (например, в Docker), без простоя приложения? Рассмотреть expand-and-contract для схемы, совместимость старой и новой версии приложения, миграции, connection draining, health checks, backup/restore и blue-green/rolling deployment. Это отдельный вопрос жизненного цикла БД, а не Kubernetes-объекта.

## Scheduling и инфраструктурные границы

- Как расследовать сложное решение Scheduler, когда одновременно действуют requests/allocatable, taints/tolerations, required/preferred affinity, topology spread, PVC topology и PodDisruptionBudget? Базовые механизмы и типовой Pending уже раскрыты; открытый пробел — составной сценарий, где несколько ограничений взаимодействуют и по отдельности выглядят допустимыми. См. [планирование Pod](Theory/04-scheduling-and-resources/scheduling-taints-affinity.md).

## Правило актуализации

При добавлении нового материала проверь, не закрыл ли он один из вопросов выше. Закрытый вопрос удаляй; частично закрытый переформулируй до конкретного оставшегося пробела. Не добавляй сюда темы только потому, что они важны: сначала проверь, чего именно не хватает в существующих Theory, Manifests или Labs.
