# Volume binding, topology и scheduling

## Почему storage влияет на scheduling

Некоторые тома доступны только в определённой зоне или на определённой Node. Kubernetes должен согласовать два набора ограничений:
- требования Pod: nodeSelector, affinity, taints/tolerations, ресурсы;
- требования storage: topology PV, доступность backend, attachment limits и правила CSI driver.

Pod может оставаться Pending даже при PVC Bound, если подходящей Node нет.

## WaitForFirstConsumer

StorageClass с `WaitForFirstConsumer` откладывает binding/provisioning до scheduling Pod-потребителя. Scheduler учитывает ограничения Pod и topology storage, после чего выбирается подходящее размещение.

Не путай:
- PVC Pending из-за ожидаемого consumer;
- PVC Pending из-за ошибки provisioner;
- Pod Pending из-за несовместимой topology или нехватки ресурсов.

Смотри одновременно Events PVC и Pod:

```bash
kubectl describe pvc <claim> -n <ns>
kubectl describe pod <pod> -n <ns>
kubectl get events -n <ns> --sort-by=.metadata.creationTimestamp
kubectl get pv -o wide
kubectl get nodes -L topology.kubernetes.io/zone
```

## PV nodeAffinity и local storage

Local PV должен указывать nodeAffinity, соответствующую Node с локальным диском. Это ограничивает размещение Pod. Если Node недоступна, Kubernetes не может просто перенести локальные данные на другую машину.

Проверь:
- hostname/labels Node;
- nodeAffinity в PV;
- taints и tolerations;
- свободные CPU/RAM;
- CSI topology и доступные topology segments.

## Multi-zone cloud volumes

Блочный диск облака часто привязан к зоне доступности. Пересоздание Pod в другой зоне может потребовать detach/attach в поддерживаемом режиме, но не все backend допускают межзонное перемещение. Смотри topology keys, PV node affinity и документацию cloud CSI.

## Attachment limits

Node и cloud provider могут ограничивать число подключённых дисков. Даже корректный PVC может не подключиться, если достигнут лимит. Диагностируй Events Pod, VolumeAttachment (для соответствующих CSI workflows), логи controller и состояние backend.

```bash
kubectl get volumeattachments
kubectl describe volumeattachment <name>
kubectl describe node <node>
```

Объект VolumeAttachment — cluster-scoped; его наличие/использование зависит от CSI и типа volume.

## Безопасность

Не удаляй VolumeAttachment вручную и не выполняй force detach только потому, что Pod завис. Сначала установи, что прежняя Node действительно не использует volume и backend подтверждает detach. Одновременное подключение одного блочного диска в режиме, не допускающем multi-writer, может повредить файловую систему.

Официально: [Storage Classes — volume binding mode](https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode), [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/).
