# PersistentVolume и PersistentVolumeClaim

## Разделение ответственности

**PV (PersistentVolume)** — cluster-scoped объект, описывающий доступный ресурс хранения. **PVC (PersistentVolumeClaim)** — namespaced-запрос приложения на storage. Pod ссылается на PVC, а не выбирает физический диск напрямую.

PVC описывает прежде всего:
- `resources.requests.storage` — требуемую ёмкость;
- `accessModes` — требуемый режим доступа;
- `storageClassName` — класс хранилища или явный отказ от класса;
- иногда `volumeMode` — файловая система или raw block;
- selector — ограничения на выбор статического PV.

PVC не является backup и не гарантирует, что backend доступен, смонтирован или исправен.

## Binding

Контроллер сопоставляет PVC с PV, учитывая размер, access mode, volume mode, StorageClass и selector. Успешная связь отображается как `Bound`. Один PV в обычной модели связывается с одним PVC.

```bash
kubectl get pv
kubectl get pvc -A
kubectl describe pvc <claim> -n <namespace>
kubectl describe pv <pv>
```

Основные состояния PVC/PV:
- `Pending` — claim ещё не связан с PV; возможен ожидающий dynamic provisioning или delayed binding;
- `Bound` — claim связан с PV;
- `Available` — PV свободен;
- `Released` — claim удалён, но PV ещё удерживает прежнюю связь/данные;
- `Failed` — ошибка обработки ресурса.

## Static provisioning

Администратор заранее создаёт PV, затем пользователь создаёт PVC с совместимыми параметрами. Для учебного local PV необходимо заранее подготовить путь на конкретной Node и корректную nodeAffinity. Статический PV не создаёт физический диск автоматически.

Пример PVC, который явно запрашивает класс без StorageClass:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: manual-claim
  namespace: default
spec:
  storageClassName: ""
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Пустая строка отличается от отсутствующего поля: она отключает автоматический выбор default StorageClass и полезна для поиска заранее созданного PV без класса.

## volumeMode: Filesystem и Block

По умолчанию используется `Filesystem`: Kubernetes/driver предоставляет файловую систему и приложение монтирует каталог. `Block` предоставляет raw block device в контейнер; приложение должно уметь работать с блочным устройством и самостоятельно управлять разметкой/файловой системой, если это требуется. PVC и PV должны иметь совместимый volumeMode.

## Lifecycle и защита

Удаление Pod обычно не удаляет PVC. Удаление PVC может привести к освобождению или удалению backend volume в зависимости от reclaim policy и provisioner. Есть protection finalizers, предотвращающие удаление PVC, пока он используется Pod, и PV, пока он связан с claim. Не удаляй finalizer вручную для «ускорения» — сначала выясни, почему контроллер не завершает операцию.

## Что означает Bound на практике

`Bound` подтверждает только binding. Дальше возможны ошибки:
1. Pod не назначается на Node из-за topology/affinity.
2. CSI не может attach volume.
3. Node plugin не может stage/publish volume.
4. Файловая система не монтируется.
5. Процессу не хватает прав.
6. Приложение пишет не в тот путь.

Поэтому расследование всегда продолжается через Events Pod, CSI и Linux mount state.

Официально: [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/).
