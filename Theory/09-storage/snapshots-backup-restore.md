# Volume snapshots, backup и restore

## Snapshot не равен backup

Snapshot — point-in-time представление состояния volume, обычно реализованное storage backend. Backup — процесс защиты данных с определённой политикой хранения, независимым местом хранения, проверкой целостности и процедурой восстановления.

Snapshot может:
- находиться в том же storage account/регионе и разделять его failure domain;
- быть crash-consistent, но не application-consistent;
- зависеть от CSI driver и backend;
- требовать отдельной политики retention.

Для БД согласованность часто требует quiesce/hooks, native backup или координации с самой СУБД.

## Kubernetes snapshot API

CSI snapshot workflow использует CRD/API-ресурсы, обычно:
- VolumeSnapshotClass — параметры snapshot driver и deletion policy;
- VolumeSnapshot — запрос snapshot;
- VolumeSnapshotContent — cluster-scoped связь с backend snapshot.

Эти API не следует считать встроенными в каждый кластер автоматически: должны быть установлены snapshot CRDs, controller и совместимый CSI driver.

```bash
kubectl get volumesnapshotclass
kubectl get volumesnapshot -A
kubectl describe volumesnapshot <snapshot> -n <ns>
kubectl get volumesnapshotcontent
```

Пример VolumeSnapshotClass — только шаблон, имя driver нужно заменить:

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: example-snapshot-class
driver: csi.example.invalid
deletionPolicy: Retain
```

## Restore

Обычно новый PVC создаётся с `dataSource`, указывающим на VolumeSnapshot. Новый claim должен быть совместим с StorageClass, driver, topology и размером snapshot. Поддержка restore зависит от CSI implementation.

Перед восстановлением:
1. выбери корректную точку восстановления;
2. проверь snapshot ReadyToUse и события;
3. создай новый PVC, не перезаписывая оригинал;
4. подключи восстановленный claim к изолированному Pod;
5. проверь файлы и прикладную целостность;
6. только после проверки переключай приложение по change plan.

## RPO и RTO

- **RPO** — максимально допустимая потеря данных по времени.
- **RTO** — целевое время восстановления сервиса.

Частота snapshot/backup должна соответствовать RPO, а регулярно выполняемые restore tests — RTO. Наличие зелёного статуса backup job не доказывает, что восстановление возможно.

## Обязательные вопросы к платформе

- Где физически хранятся snapshot/backup?
- Какова retention policy и кто может удалять копии?
- Есть ли cross-zone/cross-account/внеплощадочная копия?
- Поддерживается ли application-consistent backup?
- Как проверяется целостность?
- Кто владелец процедуры и когда был последний restore test?

Официально: [Volume Snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/), [CSI Snapshotter](https://github.com/kubernetes-csi/external-snapshotter).
