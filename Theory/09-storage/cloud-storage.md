# Типы storage в инфраструктуре и облаках

## Block, File и Object

| Тип | Интерфейс | Примеры использования | Особенности |
|---|---|---|---|
| Block | блочное устройство, поверх него filesystem или raw block | БД, диски VM, низкоуровневый I/O | часто привязан к зоне/Node attach workflow |
| File | общий файловый namespace по NFS/SMB или vendor protocol | shared uploads, shared content | совместный доступ и семантика locking зависят от backend |
| Object | API объектов/buckets | архивы, backups, media, data lake | не POSIX filesystem; доступ через API/SDK |

PVC и CSI наиболее естественно интегрируют block/file storage. Object storage обычно используется приложением напрямую через SDK/API или через отдельный gateway; монтирование object storage как filesystem имеет особые ограничения и не эквивалентно POSIX storage.

## Примеры облачных моделей

- AWS EBS — block storage для EC2 и Kubernetes через EBS CSI; важны AZ, attachment и volume type.
- AWS EFS — managed network file system; подходит для shared file access при соблюдении ограничений throughput/permissions.
- Azure Disk / Azure Files — разные block/file модели с разными ограничениями и CSI drivers.
- Google Persistent Disk / Filestore — block/file модели с topology и access constraints.

Это примеры категорий, а не универсальная рекомендация. Сверяй актуальную матрицу возможностей, версии Kubernetes и CSI driver.

## Что спросить у платформенной команды

- Block или file backend?
- Какие access modes реально поддерживаются?
- Есть ли ограничения по зонам и Node attachment?
- Каковы IOPS/throughput/latency guarantees?
- Как устроены encryption, keys и identity?
- Как работает snapshot/backup/restore?
- Кто управляет lifecycle backend volume?
- Есть ли quotas и лимиты на количество дисков?

## Поддержка в Kubernetes

Проверяй StorageClass provisioner и параметры, CSIDriver, CSINode, PVC/PV и события Pod. Не предполагай, что одинаковый YAML работает в разных облаках: `parameters`, topology, mount options и snapshot support vendor-specific.

Официальные страницы: [AWS EBS CSI](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html), [AWS EFS CSI](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html), [Azure Disk CSI](https://learn.microsoft.com/azure/aks/azure-disk-csi), [GKE Persistent Volumes](https://cloud.google.com/kubernetes-engine/docs/concepts/persistent-volumes).
