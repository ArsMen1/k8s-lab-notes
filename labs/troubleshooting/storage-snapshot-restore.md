# Lab: Проверка snapshot и восстановление PVC

## Требования

Нужны установленные VolumeSnapshot CRDs/controller и CSI driver с поддержкой snapshots. В обычном kind без соответствующей интеграции эта лаборатория не выполнится. Используй только disposable данные.

## Цель

Проверить не только создание snapshot, но и фактическое восстановление данных в новый PVC.

## 1. Проверь возможности

```bash
kubectl api-resources | grep -i volumesnapshot
kubectl get volumesnapshotclass
kubectl get csidrivers
```

Если API resources или snapshot class отсутствуют, остановись: сначала нужна поддержка платформы. Не устанавливай случайный driver/provisioner.

## 2. Подготовь тестовые данные

Создай PVC и Pod по шаблону своего StorageClass, запиши уникальный marker-файл в mount path и проверь его содержимое. Зафиксируй PVC, PV, StorageClass и backend.

## 3. Создай snapshot

Используй VolumeSnapshot с корректным source PVC и VolumeSnapshotClass для своего driver. Дождись `status.readyToUse: true`, изучи Events и соответствующий VolumeSnapshotContent.

```bash
kubectl get volumesnapshot -n <ns>
kubectl describe volumesnapshot <snapshot> -n <ns>
kubectl get volumesnapshotcontent
```

## 4. Restore в новый PVC

Создай новый PVC с dataSource, указывающим на snapshot. Не восстанавливай поверх исходного claim. Дождись Bound, подключи восстановленный claim к отдельному тестовому Pod и проверь marker-файл.

## 5. Проверь прикладную целостность

Для БД одного существования файлов недостаточно. Используй native consistency/integrity checks и согласованную процедуру восстановления. Зафиксируй время snapshot, время восстановления и фактический RPO/RTO.

## Вопросы

1. Чем snapshot отличается от backup?
2. Что означает ReadyToUse и чего он не гарантирует?
3. Почему snapshot может быть crash-consistent, но не application-consistent?
4. Почему restore test важнее зелёного статуса backup job?

Теория: [snapshots/backup/restore](../../Theory/05-storage/snapshots-backup-restore.md).
