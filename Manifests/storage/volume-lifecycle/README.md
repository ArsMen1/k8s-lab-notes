# Volume lifecycle comparison manifests

Манифесты для [лаборатории сравнения emptyDir, hostPath и PVC](../../../labs/storage/volume-lifecycle-comparison.md).

## Файлы

- `namespace.yaml` — namespace `lab-volume`.
- `emptydir-pod.yaml` — Pod с временным `emptyDir`.
- `hostpath-pod.yaml` — Pod с каталогом Node `/var/lib/k8s-lab-notes/volume-lifecycle`.
- `pvc.yaml` — claim `volume-claim`, запрашивает StorageClass `local-path`.
- `pvc-pod.yaml` — Pod, который монтирует claim в `/data`.

## Перед применением

Проверь текущий context, Node и StorageClass. Если используешь другой provisioner, замени `storageClassName` в `pvc.yaml`. Не применяй весь каталог вслепую: сначала namespace, затем PVC и Pod в порядке из лаборатории.

Все манифесты предназначены только для disposable single-node кластера.
