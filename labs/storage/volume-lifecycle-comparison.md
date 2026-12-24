# Lab: Сравнение emptyDir, hostPath и PVC

## Цель

На одном и том же сценарии увидеть, где физически/логически находятся данные и что происходит с ними после удаления Pod.

После лаборатории ты должен уметь объяснить:

- почему данные в writable layer контейнера не являются постоянным хранилищем;
- почему `emptyDir` переживает рестарт контейнера, но не удаление Pod;
- почему `hostPath` может пережить удаление Pod, но привязан к конкретной Node;
- почему PVC переживает удаление Pod, пока сам claim и backend volume сохраняются.

## Условия и безопасность

Нужен disposable **одноузловой** кластер. Лаборатория использует namespace `lab-volume` и локальный каталог Node. Не запускай её в production или shared-кластере.

Для PVC нужен dynamic provisioner. Сначала проверь StorageClass:

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get storageclass
```

Если есть подходящий StorageClass, укажи его имя в `Manifests/storage/volume-lifecycle/pvc.yaml` вместо `local-path`.

Если StorageClass нет, для одноузловой лаборатории можно установить Rancher Local Path Provisioner:

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.39/deploy/local-path-storage.yaml
kubectl rollout status deployment/local-path-provisioner -n local-path-storage --timeout=120s
kubectl get storageclass local-path
```

Provisioner создаёт локальные каталоги на Node. Это удобный учебный backend, а не отказоустойчивое сетевое хранилище. В созданном StorageClass reclaim policy — `Delete`: удаление PVC может удалить каталог с данными. В этой лаборатории удаляй PVC только на этапе очистки, когда данные точно disposable.

## 1. Создай namespace

```bash
kubectl apply -f Manifests/storage/volume-lifecycle/namespace.yaml
```

## 2. emptyDir: данные живут вместе с Pod

```bash
kubectl apply -f Manifests/storage/volume-lifecycle/emptydir-pod.yaml
kubectl wait --for=condition=Ready pod/emptydir-demo -n lab-volume --timeout=120s
kubectl exec -n lab-volume emptydir-demo -- sh -c 'echo emptydir-marker > /data/marker.txt'
kubectl exec -n lab-volume emptydir-demo -- cat /data/marker.txt
```

Теперь удали Pod и создай его заново:

```bash
kubectl delete pod emptydir-demo -n lab-volume
kubectl apply -f Manifests/storage/volume-lifecycle/emptydir-pod.yaml
kubectl wait --for=condition=Ready pod/emptydir-demo -n lab-volume --timeout=120s
kubectl exec -n lab-volume emptydir-demo -- cat /data/marker.txt
```

**Ожидаемый результат:** файла нет. Новый Pod получил новый пустой `emptyDir`.

Важно: перезапуск контейнера внутри того же Pod обычно не удаляет `emptyDir`. Здесь мы удалили именно Pod.

## 3. hostPath: данные находятся на Node

```bash
kubectl apply -f Manifests/storage/volume-lifecycle/hostpath-pod.yaml
kubectl wait --for=condition=Ready pod/hostpath-demo -n lab-volume --timeout=120s
kubectl get pod hostpath-demo -n lab-volume -o wide
kubectl exec -n lab-volume hostpath-demo -- sh -c 'echo hostpath-marker > /data/marker.txt'
kubectl exec -n lab-volume hostpath-demo -- cat /data/marker.txt
```

Удали и пересоздай Pod:

```bash
kubectl delete pod hostpath-demo -n lab-volume
kubectl apply -f Manifests/storage/volume-lifecycle/hostpath-pod.yaml
kubectl wait --for=condition=Ready pod/hostpath-demo -n lab-volume --timeout=120s
kubectl get pod hostpath-demo -n lab-volume -o wide
kubectl exec -n lab-volume hostpath-demo -- cat /data/marker.txt
```

**Ожидаемый результат:** marker сохранился, если Pod снова запущен на той же Node.

`hostPath` — прямое монтирование пути Node, а не полноценная модель PV/PVC. При переносе Pod на другую Node там может оказаться другой или пустой каталог. Такой mount также может открыть контейнеру доступ к чувствительным файлам хоста. Не используй его как универсальное production-хранилище.

## 4. PVC: Pod удаляется, claim остаётся

Проверь, что в `Manifests/storage/volume-lifecycle/pvc.yaml` указан существующий StorageClass. Затем создай PVC и Pod:

```bash
kubectl apply -f Manifests/storage/volume-lifecycle/pvc.yaml
kubectl apply -f Manifests/storage/volume-lifecycle/pvc-pod.yaml
kubectl wait --for=condition=Ready pod/pvc-demo -n lab-volume --timeout=180s
kubectl get pvc,pv -n lab-volume
kubectl exec -n lab-volume pvc-demo -- sh -c 'echo pvc-marker > /data/marker.txt'
kubectl exec -n lab-volume pvc-demo -- cat /data/marker.txt
```

Удаляй только Pod, не PVC:

```bash
kubectl delete pod pvc-demo -n lab-volume
kubectl get pvc -n lab-volume
kubectl apply -f Manifests/storage/volume-lifecycle/pvc-pod.yaml
kubectl wait --for=condition=Ready pod/pvc-demo -n lab-volume --timeout=180s
kubectl exec -n lab-volume pvc-demo -- cat /data/marker.txt
```

**Ожидаемый результат:** marker сохранился. Pod пересоздан, а PVC и связанный PV остались.

Проверь связь ресурсов:

```bash
kubectl get pvc,pv -n lab-volume -o wide
kubectl describe pvc volume-claim -n lab-volume
kubectl get pod pvc-demo -n lab-volume -o yaml
```

PVC — запрос на storage, PV — предоставленный ресурс, а Pod подключает claim через `spec.volumes[].persistentVolumeClaim` и `volumeMounts`. Сам факт `Bound` не гарантирует backup или доступность backend.

## 5. Сравни результаты

| Тип | После удаления Pod | Где находится storage | Главный нюанс |
|---|---|---|---|
| `emptyDir` | Данные теряются | Временное хранилище Node | Жизненный цикл привязан к Pod |
| `hostPath` | Данные обычно остаются на той же Node | Путь файловой системы Node | Привязка к Node и риск безопасности |
| PVC | Данные обычно остаются, пока существует backend volume | За PV/PVC стоит storage provider | Сохранность зависит от provisioner, reclaim policy и backend |

Дополнительный эксперимент: перезапусти контейнер внутри Pod, не удаляя Pod, и сравни поведение `emptyDir` с удалением самого Pod.

## 6. Очистка

Сначала убедись, что данные больше не нужны. Удаление PVC может удалить backend volume согласно reclaim policy.

```bash
kubectl delete pod emptydir-demo hostpath-demo pvc-demo -n lab-volume --ignore-not-found
kubectl delete pvc volume-claim -n lab-volume
kubectl delete namespace lab-volume
```

Каталог `/var/lib/k8s-lab-notes/volume-lifecycle`, созданный `hostPath`, останется на Node после удаления Pod и namespace. Если он больше не нужен, удали **только этот тестовый каталог** на Node после проверки, что в нём нет нужных данных:

```bash
sudo rm -rf -- /var/lib/k8s-lab-notes/volume-lifecycle
```

Не удаляй Local Path Provisioner, если он используется другими лабораториями.

## Вопросы для самопроверки

1. Почему `emptyDir` переживает restart контейнера, но не удаление Pod?
2. Почему сохранность файла в `hostPath` не означает, что Pod можно безопасно перенести на другую Node?
3. Что именно остаётся после удаления Pod, если используется PVC?
4. Может ли PVC быть `Bound`, но Pod всё равно не смонтирует volume?
5. Что произойдёт с backend volume при удалении PVC и reclaim policy `Delete`?

Теория: [Volumes](../../Theory/05-storage/volumes.md), [PV/PVC](../../Theory/05-storage/persistent-volumes.md), [Storage](../../Theory/05-storage/README.md).
