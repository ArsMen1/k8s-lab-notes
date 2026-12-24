# Storage labs

Практические упражнения, связывающие Kubernetes Volume, PV/PVC, StatefulSet и Operators.

## Порядок

1. [Сравнение emptyDir, hostPath и PVC](volume-lifecycle-comparison.md) — проверь жизненный цикл данных после удаления и пересоздания Pod.
2. [PostgreSQL через CloudNativePG Operator](cloudnativepg-operator.md) — создай Custom Resource, проследи создание Pod/PVC/Service и проверь сохранность данных.

## Требования безопасности

- Используй только disposable single-node учебный кластер.
- Перед применением проверь `kubectl config current-context` и `kubectl get nodes -o wide`.
- Не запускай эти упражнения в production или shared-кластере.
- Для PVC нужен работающий StorageClass и provisioner. Установка локального provisioner описана в соответствующих лабораториях.
- Не удаляй PVC/PV и не меняй reclaim policy, пока не понимаешь, какие данные будут удалены.
