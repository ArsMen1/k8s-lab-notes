# Расширение томов, reclaim policy и lifecycle

## Расширение PVC

Увеличение возможно, если StorageClass разрешает `allowVolumeExpansion: true`, а provisioner/CSI driver и filesystem поддерживают resize. PVC можно увеличить, но нельзя штатно уменьшить.

```bash
kubectl get sc <class> -o yaml
kubectl get pvc <claim> -n <ns> -o yaml
kubectl edit pvc <claim> -n <ns>
kubectl describe pvc <claim> -n <ns>
```

Изменяй только `spec.resources.requests.storage` на большее значение. Следи за Events и условиями PVC. В зависимости от драйвера расширение может иметь controller-side и node-side этапы; filesystem resize иногда завершается при следующем mount или требует действий, описанных vendor.

Не удаляй и не пересоздавай PVC, чтобы «применить новый размер»: это не безопасный метод расширения.

## Reclaim policy

Reclaim policy задаёт, что делать с PV после удаления связанного PVC:
- **Retain** — PV и данные остаются для ручного восстановления/очистки;
- **Delete** — provisioner может удалить PV и физический backend volume;
- **Recycle** — устаревший механизм, не использовать в новых конфигурациях.

Для динамических PV политика обычно наследуется из StorageClass на момент provisioning. Изменение StorageClass не обязательно меняет уже созданные PV.

## Retain workflow

После удаления claim PV обычно переходит в Released. Для повторного использования требуется административная процедура, учитывающая старый claimRef и безопасность данных. Не очищай claimRef и не переводить PV в Available автоматически: сначала проверь, кому принадлежат данные и есть ли backup.

## PVC protection

Finalizer защиты PVC/PV предотвращают удаление ресурса, пока он используется или связан с другим объектом. Если PVC завис в Terminating:
- найди Pod, использующие claim;
- проверь Events и finalizers;
- проверь CSI detach/unmount;
- выясни, не потеряна ли Node;
- передай проблему владельцам платформы, если требуется backend recovery.

Ручное удаление finalizer может оставить volume в неопределённом состоянии или привести к потере данных.

## Что проверить перед удалением

- точный namespace/name PVC и workload owner;
- все Pod, которые используют claim;
- reclaim policy связанного PV;
- фактический backend volume ID;
- наличие проверенного backup и процедуру restore;
- согласование владельца приложения.

Официально: [Persistent Volumes — reclaiming](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#reclaiming), [Resizing Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#resizing-an-in-use-persistentvolumeclaim).
