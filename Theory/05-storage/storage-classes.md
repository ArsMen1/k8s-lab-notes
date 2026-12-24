# StorageClass и dynamic provisioning

## Назначение

StorageClass описывает класс хранилища и параметры, по которым provisioner создаёт volume. При dynamic provisioning пользователь создаёт PVC, а provisioner автоматически выделяет backend storage и PV.

StorageClass — cluster-scoped объект. Его наличие не означает, что драйвер исправен или что backend может выделить диск.

## Ключевые поля

- `provisioner` — имя provisioner/CSI driver, который обслуживает класс;
- `parameters` — vendor-specific настройки: тип диска, tier, filesystem и т. п.;
- `reclaimPolicy` — поведение после удаления PVC: обычно Delete или Retain;
- `volumeBindingMode` — когда выполнять binding/provisioning;
- `allowVolumeExpansion` — разрешено ли увеличение тома;
- `mountOptions` — параметры mount, которые должны поддерживаться backend/драйвером.

Пример — только схема полей, не готовый класс для применения:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: example-class
provisioner: csi.example.invalid
parameters:
  type: replace-with-provider-value
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

Значения provisioner и parameters нужно брать из документации конкретного CSI driver. Несуществующий provisioner не становится рабочим от создания YAML.

## Default StorageClass

Если PVC не указывает `storageClassName`, Kubernetes может назначить default StorageClass. Если default-классов несколько, Kubernetes использует самый недавно созданный StorageClass, помеченный как default. Это может привести к неожиданному классу для PVC без явного `storageClassName`, поэтому в критичных манифестах лучше задавать класс явно. Если требуется PVC без класса, укажи `storageClassName: ""`.

```bash
kubectl get storageclass
kubectl describe storageclass <name>
kubectl get pvc -A
kubectl describe pvc <claim> -n <ns>
```

## Immediate и WaitForFirstConsumer

- `Immediate`: provisioning/binding начинается сразу после создания PVC. В multi-zone инфраструктуре том может оказаться в зоне, где Pod не сможет быть запущен.
- `WaitForFirstConsumer`: provisioning/binding откладывается до появления Pod-потребителя, чтобы учитывать scheduling constraints и topology.

При `WaitForFirstConsumer` PVC может оставаться Pending до создания Pod. Это не обязательно ошибка. Проверяй Events и scheduler decisions, а не пытайся «лечить» claim случайным PV.

## Диагностика provisioning

1. `kubectl describe pvc` — точное событие и сообщение provisioner.
2. `kubectl get sc -o yaml` — provisioner, parameters, binding mode.
3. `kubectl get csidrivers` и `kubectl get pods -A` — зарегистрирован ли CSI и работают ли его компоненты.
4. Логи CSI controller/provisioner — ошибки API облака, quota, credentials и backend.
5. Проверка cloud/storage console — существует ли volume и в какой зоне.

Не выводи из Pending единственную причину. Возможны quota, права облачной identity, лимит дисков, неверный параметр класса, topology, недоступный API и отсутствие подходящего драйвера.

Официально: [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/), [Dynamic Volume Provisioning](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/).
