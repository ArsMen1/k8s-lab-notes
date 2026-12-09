# Storage troubleshooting: диагностический runbook

## Правила расследования

1. Сначала установи impact: один Pod, namespace, Node, StorageClass или весь кластер.
2. Зафиксируй точное время и последние изменения.
3. Собирай read-only evidence до любых исправлений.
4. Разделяй provisioning, scheduling, attach, mount, permissions и application I/O.
5. Не удаляй PVC/PV, VolumeAttachment и не делай force detach без подтверждённого плана восстановления.

## Быстрый сбор состояния

```bash
kubectl get pod,pvc -n <ns> -o wide
kubectl describe pod <pod> -n <ns>
kubectl describe pvc <claim> -n <ns>
kubectl get pv -o wide
kubectl get sc
kubectl get events -n <ns> --sort-by=.metadata.creationTimestamp
kubectl get csidrivers
kubectl get csinodes
kubectl get volumeattachments
```

Для больших кластеров ограничивай запросы namespace/label и не выгружай секреты без необходимости.

## Дерево решений

### PVC Pending

- Есть ли default StorageClass или явно заданный class?
- Поддерживает ли class нужные accessModes и volumeMode?
- Есть ли событие ProvisioningFailed?
- Используется ли WaitForFirstConsumer и создан ли Pod-потребитель?
- Совместима ли topology с scheduling constraints?
- Есть ли quota, backend capacity и credentials у provisioner?

### PVC Bound, Pod Pending

- Проверь scheduler Events: node affinity, topology, taints, ресурсы.
- Для local PV проверь nodeAffinity.
- Для zonal disk проверь zone Node и PV.
- Не считай PVC Bound подтверждением готовности volume.

### FailedAttachVolume

- Есть ли VolumeAttachment и какая у него ошибка?
- Работает ли CSI controller/attacher?
- Не достигнут ли attachment limit?
- Не использует ли volume прежняя Node?
- Что сообщает backend о состоянии attachment?

### FailedMount

- Работает ли CSI node plugin на целевой Node?
- Есть ли ошибки stage/publish, filesystem, mount options?
- Есть ли устройство и filesystem на Node (если это block volume)?
- Не read-only ли mount?
- Не блокирует ли операцию SELinux/AppArmor или права?

### Permission denied

- UID/GID процесса и numeric owner каталога;
- mode bits/ACL и права на каждый parent directory;
- fsGroup и поведение CSI;
- NFS root-squash;
- SELinux labels и readOnly mount.

### No space left

- `df -hT` и `df -i` внутри mount;
- quota backend;
- node ephemeral storage отдельно от PVC;
- удалённые открытые файлы и рост логов.

### Медленный I/O

- приложение p95/p99;
- iostat/Node metrics;
- backend latency, IOPS/throughput throttling;
- noisy neighbors и storage quota.

## Эскалация

Передай платформенной команде:
- namespace, Pod, PVC, PV, StorageClass;
- Node и zone;
- CSI driver и его версии;
- timestamps и Events;
- VolumeAttachment name/status (если есть);
- backend volume ID;
- последние изменения и уже выполненные безопасные проверки.

Не прикладывай credentials, Secret manifests и чувствительные данные приложения.

## Что нельзя делать без change approval

- удалять PVC/PV, если не доказано, что данные disposable;
- удалять VolumeAttachment или вручную снимать finalizers;
- force detach volume от Node;
- форматировать устройство или запускать fsck на смонтированной ФС;
- рекурсивно выполнять chown/chmod на production data;
- менять StorageClass или CSI DaemonSet наугад;
- запускать fio на volume с данными.
