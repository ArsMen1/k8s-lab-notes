# Volumes в Kubernetes

## Зачем нужен Volume

Файловая система контейнера обычно эфемерна: после пересоздания контейнера его writable layer не является надёжным местом для пользовательских данных. Volume предоставляет Pod общий или внешний источник данных, который монтируется в контейнер по указанному пути.

Важно различать:
- **контейнер** — получает mount в свой mount namespace;
- **Pod** — задаёт volumes и жизненный цикл Pod-level volume;
- **Node** — на ней kubelet и runtime выполняют подготовку mount;
- **backend** — локальный каталог, диск, сетевое хранилище или CSI-система.

## Основные типы

| Тип | Жизненный цикл | Типичный сценарий | Ограничения |
|---|---|---|---|
| `emptyDir` | Пока существует Pod на Node | временные файлы, cache, обмен между контейнерами | удаляется вместе с Pod |
| `hostPath` | Файл/каталог на конкретной Node | доступ к системным файлам Node, специальные агенты | привязка к Node, риск безопасности |
| `local` PV | Локальный диск/путь Node через PV | локальный SSD с учётом topology | Pod может запускаться только на подходящей Node |
| `persistentVolumeClaim` | По lifecycle PVC/PV и backend | данные БД и stateful-приложений | поведение зависит от storage provider |
| CSI ephemeral | Создаётся для Pod через CSI | специализированный временный volume | поддержка зависит от драйвера |
| `configMap`, `secret`, `projected` | Управляются API Kubernetes | конфигурация и credentials | не предназначены для больших/постоянных данных |

## emptyDir

`emptyDir` создаётся после назначения Pod на Node и доступен контейнерам Pod, которые его монтируют. После перезапуска отдельного контейнера данные обычно сохраняются, пока Pod остаётся тем же. После удаления Pod данные удаляются.

Варианты:
- без `medium` — backing storage обычно локальное хранилище Node;
- `medium: Memory` — tmpfs в памяти. Потребление памяти относится к контейнеру, который записывает данные в этот volume; если у контейнера нет memory limit, tmpfs может расходовать память Node в пределах доступных ресурсов;
- `sizeLimit` — ограничение размера volume. Оно не заменяет memory limit контейнера и не является гарантией отдельной квоты на физическом диске.

Пример:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cache-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "while true; do date >> /cache/ticks; sleep 10; done"]
      volumeMounts:
        - name: cache
          mountPath: /cache
  volumes:
    - name: cache
      emptyDir:
        sizeLimit: 256Mi
```

Проверка:

```bash
kubectl exec cache-demo -- tail /cache/ticks
kubectl delete pod cache-demo
```

После пересоздания Pod прежний каталог не является persistent storage.

## hostPath и local PV — не одно и то же

`hostPath` монтирует путь Node напрямую в Pod и сам по себе не предоставляет полноценную модель PV/PVC. Он может случайно дать Pod доступ к чувствительным файлам хоста. Не используй его как простой способ «сделать данные постоянными» в production.

Local PV — это PersistentVolume с `local:` и обязательным `nodeAffinity`. Scheduler учитывает, на какой Node находится том. Это лучше интегрировано с PV/PVC, но отказ Node или локального диска может сделать данные недоступными. Поле capacity у local PV участвует в подборе PV/PVC, но само по себе не ограничивает объём, который процесс может записать в каталог на Node: фактический предел задаёт filesystem/диск и дополнительные механизмы квот, если они настроены.

## subPath и mountPath

`mountPath` — путь внутри контейнера. `subPath` монтирует подкаталог volume вместо всего корня. Проверь, не перекрывает ли mountPath файлы, которые были в image. Для конфигурационных файлов учитывай особенности обновления projected volumes и subPath: обновления ConfigMap/Secret не всегда отражаются в уже смонтированном subPath.

## Практическое сравнение lifecycle

Чтобы не путать «данные пережили рестарт контейнера» с «данные пережили удаление Pod», выполни [лабораторию сравнения emptyDir, hostPath и PVC](../../labs/storage/volume-lifecycle-comparison.md). В ней один и тот же marker-файл проверяется до и после удаления/пересоздания Pod.

## Диагностика

```bash
kubectl get pod <pod> -n <ns> -o yaml
kubectl describe pod <pod> -n <ns>
kubectl get pod <pod> -n <ns> -o jsonpath='{.spec.volumes}'
kubectl get pod <pod> -n <ns> -o jsonpath='{.spec.containers[*].volumeMounts}'
kubectl exec -n <ns> <pod> -c <container> -- findmnt
kubectl exec -n <ns> <pod> -c <container> -- df -h
```

Сначала установи тип volume, затем выясни его lifecycle и backing storage. Не делай вывод о сохранности данных только по тому, что путь существует внутри контейнера.

Официально: [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/), [emptyDir](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir), [hostPath](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath).
