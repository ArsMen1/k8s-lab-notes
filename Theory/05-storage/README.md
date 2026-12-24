# Kubernetes Storage: от Volume до CSI и troubleshooting

Этот раздел объясняет storage на трёх уровнях: Kubernetes API (PV/PVC/StorageClass), интеграция с инфраструктурой (CSI, topology, attach/mount) и Linux/backend (filesystem, permissions, I/O). Цель — уметь диагностировать путь данных от PVC до процесса приложения.

## Маршрут изучения

| № | Тема | Что нужно понять |
|---|---|---|
| 1 | [Volumes](volumes.md) | emptyDir, hostPath, local, PVC, subPath, ephemeral vs persistent |
| 2 | [PersistentVolume и PVC](persistent-volumes.md) | binding, lifecycle, volumeMode, статическое выделение |
| 3 | [StorageClass](storage-classes.md) | dynamic provisioning, provisioner, parameters, reclaimPolicy |
| 4 | [Binding и topology](volume-binding-topology.md) | Immediate, WaitForFirstConsumer, zones, nodeAffinity, attach limits |
| 5 | [CSI architecture](csi-architecture.md) | Controller/Node plugins, CSI RPC, VolumeAttachment, CSINode |
| 6 | [Filesystem и Linux](filesystem-linux.md) | ext4/XFS, mount, blocks, inode, I/O diagnostics |
| 7 | [Permissions](permissions.md) | UID/GID, runAsUser, fsGroup, ACL, NFS root-squash |
| 8 | [Expansion и reclaim](expansion-and-reclaim.md) | resize, Retain/Delete, finalizers, lifecycle |
| 9 | [Snapshots, backup, restore](snapshots-backup-restore.md) | CSI snapshots, consistency, RPO/RTO |
| 10 | [Storage performance](storage-performance.md) | IOPS, throughput, latency, throttling |
| 11 | [Cloud storage](cloud-storage.md) | block/file/object, облачные CSI |
| 12 | [Troubleshooting runbook](troubleshooting.md) | диагностика по симптомам и безопасная эскалация |

## Базовая архитектурная модель

```text
Приложение в контейнере
        |
   volumeMount
        |
      Pod
        |
       PVC  <--- запрос: capacity / access mode / StorageClass
        |
   PV (Bound)
        |
  CSI Controller ---- backend volume / cloud API
        |
  CSI Node Plugin ---- device / filesystem / mount на Node
        |
     Storage backend
```

Схема упрощённая: не каждый CSI driver требует отдельного attach, stage или filesystem mount. Для object storage приложение обычно использует API/SDK, а не PVC.

## Access modes — важные нюансы

| Режим | Смысл | Что не следует предполагать |
|---|---|---|
| RWO | read-write mount с одной Node | это не обязательно один Pod |
| ROX | read-only mount с нескольких Node | поддержка зависит от backend |
| RWX | read-write mount с нескольких Node | не гарантирует согласованную запись/locking |
| RWOP | read-write mount одним Pod | нужна поддержка CSI и подходящей версии |

Access mode — характеристика возможности подключения, а не механизм распределённой блокировки. Для БД нужны собственные механизмы согласованности/репликации.

## Жизненный цикл в двух фазах

**Provisioning/binding:** PVC создаётся → static PV подбирается или StorageClass вызывает provisioner → появляется PV → PVC становится Bound.

**Использование:** Pod ссылается на PVC → scheduler учитывает topology → при необходимости CSI выполняет attach → node plugin stage/publish → filesystem доступна контейнеру.

Поэтому:
- PVC Pending — проблема может быть в provisioning/binding или ожидающем consumer;
- PVC Bound + Pod Pending — возможна scheduling/topology проблема;
- FailedAttachVolume — исследуй controller/backend attachment;
- FailedMount — исследуй node plugin, mount и filesystem;
- Permission denied — исследуй Linux identity/permissions;
- No space left — отличи capacity от inode и Node ephemeral storage.

## Быстрый сбор состояния

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get sc
kubectl get csidrivers
kubectl get csinodes
kubectl get pv
kubectl get pvc -A
kubectl get volumeattachments
kubectl describe pvc <claim> -n <ns>
kubectl describe pod <pod> -n <ns>
kubectl get events -n <ns> --sort-by=.metadata.creationTimestamp
```

Сначала проверь контекст и namespace. Команды read-only, но широкие запросы в больших кластерах могут быть шумными — сужай scope.

## Практика и связанные материалы

- [Storage manifests](../../Manifests/storage/README.md) — учебные YAML и prerequisites.
- [Сравнение emptyDir, hostPath и PVC](../../labs/storage/volume-lifecycle-comparison.md) — проверка сохранности данных после удаления Pod.
- [PostgreSQL через CloudNativePG Operator](../../labs/storage/cloudnativepg-operator.md) — CR → Operator → Pod/PVC/Service и проверка persistence.
- [P0 fundamentals](../../labs/fundamentals-p0/README.md) — PVC Pending и StatefulSet.
- [Permission denied lab](../../labs/troubleshooting/storage-permissions.md).
- [Attach/detach lab](../../labs/troubleshooting/storage-attach-detach.md).
- [Capacity/inodes lab](../../labs/troubleshooting/storage-capacity-and-inodes.md).
- [Snapshot/restore lab](../../labs/troubleshooting/storage-snapshot-restore.md).
- [StatefulSet](../01-workloads/statefulset.md) — ordinal, volumeClaimTemplates и PVC retention.
- [Resources/QoS: Disk I/O](../04-scheduling-and-resources/disk-io-performance.md) — Node I/O и performance.

## Production safety checklist

- Не удаляй PVC/PV, пока не выяснены reclaim policy, владелец данных и backup.
- Не удаляй VolumeAttachment и не делай force detach без подтверждения backend state.
- Не форматируй и не запускай filesystem repair на смонтированном volume.
- Не выполняй рекурсивные chmod/chown на production data без согласования.
- Не запускай fio на volume с данными.
- Snapshot не считай backup, пока не проверены независимость копии и restore.
- Не называй CSI причиной, пока не установил этап, на котором произошёл сбой.

## Официальная документация

- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Dynamic Volume Provisioning](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/)
- [Volume Snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/)
- [Configure a Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [CSI specification](https://github.com/container-storage-interface/spec)
