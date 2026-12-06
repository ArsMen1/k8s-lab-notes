# CSI: архитектура и путь volume от PVC до контейнера

## Что такое CSI

Container Storage Interface — стандартный интерфейс между Kubernetes и storage vendor. Kubernetes не обязан знать внутреннее устройство каждого массива или облачного диска: CSI driver реализует операции выделения, подготовки, подключения и публикации volume.

Обычно driver состоит из двух логических частей:
- **Controller Plugin** — операции уровня backend/control plane: создание/удаление volume, attach/detach, snapshots, expansion;
- **Node Plugin** — операции на Node: подготовка устройства/файловой системы и mount в Pod.

Реальное развертывание часто включает sidecar-контейнеры: external-provisioner, external-attacher, external-resizer, node-driver-registrar и другие. Набор зависит от возможностей драйвера.

## Путь от PVC к mount

Упрощённая последовательность для динамического CSI volume:
1. Пользователь создаёт PVC.
2. external-provisioner наблюдает claim и вызывает CSI Controller CreateVolume.
3. Backend создаёт volume; Kubernetes получает PV.
4. Scheduler выбирает Node с учётом topology.
5. Для attach-required драйвера контроллер инициирует attach; появляется/обновляется VolumeAttachment.
6. CSI Controller выполняет ControllerPublishVolume.
7. Kubelet через CSI Node Plugin подготавливает volume (NodeStageVolume, если реализовано).
8. Volume публикуется в каталог Pod (NodePublishVolume).
9. Контейнер получает mount по volumeMounts.

Это концептуальная схема: не каждый driver использует все RPC, а некоторые volume не требуют отдельного attach.

## Объекты для диагностики

```bash
kubectl get csidrivers
kubectl describe csidriver <driver>
kubectl get csinodes
kubectl describe csinode <node>
kubectl get volumeattachments
kubectl get pods -A -o wide
```

- **CSIDriver** — возможности и поведение CSI driver, зарегистрированного в API.
- **CSINode** — сведения о CSI drivers, зарегистрированных на конкретной Node, включая topology/limits.
- **VolumeAttachment** — запрос/состояние attach для CSI volume, если driver использует attach workflow.

Регистрация CSIDriver не доказывает, что node plugin работает на каждой Node. Проверяй DaemonSet, Pod placement и логи.

## Диагностика по этапу

| Событие/симптом | Вероятный этап | Куда смотреть |
|---|---|---|
| PVC Pending, ProvisioningFailed | CreateVolume/provisioning | PVC Events, provisioner/controller logs, backend quota/API |
| FailedAttachVolume | ControllerPublishVolume | VolumeAttachment, attacher/controller logs, Node и backend |
| FailedMount | NodeStage/NodePublish или mount | kubelet events, node plugin logs, filesystem/device |
| Volume не виден на одной Node | registration/node plugin | CSINode, DaemonSet, node plugin logs |
| ExpandVolume не завершился | controller/node expansion | PVC Events, resizer logs, filesystem resize |

## Команды

```bash
kubectl get pods -A | grep -i csi
kubectl get ds -A | grep -i csi
kubectl logs -n <driver-ns> <controller-pod> -c <container> --since=30m
kubectl logs -n <driver-ns> <node-pod> -c <container> --since=30m
kubectl describe pod <workload-pod> -n <ns>
```

Имена namespace, Pod и контейнеров у разных vendor отличаются. Не копируй команду с выдуманным именем: сначала найди реальные ресурсы и контейнеры.

## Безопасность

Не перезапускай весь CSI DaemonSet, не удаляй VolumeAttachment и не выполняй force detach без оценки blast radius. CSI controller может обслуживать множество приложений. Собирай timestamps, request IDs и backend volume ID, затем передавай владельцам платформы.

Официально: [CSI](https://kubernetes.io/docs/concepts/storage/volumes/#csi), [CSI specification](https://github.com/container-storage-interface/spec).
