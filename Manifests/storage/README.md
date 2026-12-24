# Storage manifests

Учебные ресурсы для PV/PVC/CSI. Перед применением проверь контекст и используй только disposable учебный кластер.

## Проверка возможностей кластера

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get storageclass
kubectl get csidrivers
kubectl get csinodes
```

Если default StorageClass отсутствует, PVC без `storageClassName` может остаться Pending. Не подставляй случайное имя класса. StorageClass и CSI driver в этом каталоге не устанавливаются: их предоставляет инфраструктура кластера.

## Базовый dynamic PVC сценарий

```bash
kubectl apply -f Manifests/storage/namespace.yaml
kubectl apply -f Manifests/storage/pvc.yaml
kubectl get pvc -n lab-p0
kubectl describe pvc demo-data -n lab-p0
kubectl apply -f Manifests/storage/pod.yaml
kubectl get pvc,pod -n lab-p0 -w
```

Watch запускается после создания Pod намеренно: если StorageClass использует `volumeBindingMode: WaitForFirstConsumer`, PVC может оставаться Pending до появления Pod-потребителя. Ожидание `kubectl get pvc -w` до создания Pod заблокирует выполнение следующих команд в том же терминале.

Сверь фактические имена ресурсов в YAML перед выполнением. Не считай `kubectl apply -f <directory>/` зависимостно-безопасным порядком. Не применяй весь репозиторий целиком.

## Сравнение lifecycle Volume

Каталог [volume-lifecycle](volume-lifecycle/README.md) содержит отдельные манифесты для эксперимента с `emptyDir`, `hostPath` и PVC. Для PVC нужен существующий StorageClass; по умолчанию в учебном манифесте указано имя `local-path`. Инструкция по установке Local Path Provisioner и проверке сохранности данных находится в [Storage labs](../../labs/storage/volume-lifecycle-comparison.md).

## Примеры, которые не являются готовыми к применению

Файлы с суффиксом `.yaml.example` намеренно не применяются через `kubectl apply -f` каталога.

- `storageclass-template.yaml.example` — шаблон StorageClass. Замени provisioner и parameters по документации установленного CSI driver.
- `pv-local-example.yaml.example` и `pvc-local-example.yaml.example` — static local PV для disposable single-node cluster. Нужно заранее создать каталог на Node и заменить hostname. Local PV привязан к Node и не является переносимым сетевым хранилищем. Указанная в PV capacity нужна Kubernetes для сопоставления с PVC, но сама по себе не ограничивает фактическое заполнение каталога на Node.

Не создавай фиктивный provisioner: наличие StorageClass с неверным именем driver не создаёт storage backend. CSI Driver/Node Plugin устанавливается и регистрируется платформенной командой или vendor chart.

## Что не входит в kind по умолчанию

Обычный kind-кластер сам по себе не предоставляет полноценный cloud CSI attach/detach, vendor snapshots или managed block/file storage. Для этих тем нужна подходящая CSI-интеграция и backend. Локальный provisioner, если он установлен, не доказывает работу облачного storage lifecycle.

## Очистка

Перед удалением проверь Pod, PVC, PV, reclaimPolicy и backend volume. Удаление PVC при reclaimPolicy Delete может удалить физический volume и данные. Не удаляй PVC/PV автоматически в cleanup-скриптах без явного подтверждения, что данные disposable.
