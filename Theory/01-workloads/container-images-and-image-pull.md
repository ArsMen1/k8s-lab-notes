# Container images и ImagePull

В Pod template указывается образ контейнера, например:

```yaml
spec:
  containers:
    - name: web
      image: nginx:alpine
      imagePullPolicy: IfNotPresent
```

Если в имени не указан registry, Kubernetes использует Docker Hub. Короткая ссылка `nginx:alpine` обычно нормализуется runtime как `docker.io/library/nginx:alpine`: `library` — namespace официальных образов Docker Hub. Если registry указан явно, например `registry.example.com/team/app:v1`, образ загружается оттуда.

## Кто загружает образ

1. Scheduler назначает Pod на Node.
2. Kubelet на этой Node обрабатывает Pod и обращается к container runtime через CRI.
3. Runtime разрешает имя образа, при необходимости получает его из registry и подготавливает к запуску контейнера.
4. Для приватного registry kubelet предоставляет runtime подходящие credentials, например из `imagePullSecrets` или настроенного credential provider.
5. Runtime запускает контейнер из локально доступного образа.

Kubelet управляет процессом запуска Pod, но сетевую загрузку и хранение образа выполняет container runtime (например, containerd или CRI-O).

## На что обратить внимание

- **Имя и тег:** проверь registry, repository и tag; тег должен существовать.
- **Доступ к registry:** проверь DNS, сетевой маршрут, TLS trust и доступность registry с Node.
- **Credentials:** проверь наличие нужного Secret в том же namespace, что и Pod, и корректную ссылку в `imagePullSecrets`.
- **Image pull policy:** `Always`, `IfNotPresent` и `Never` меняют условия обращения к registry. Не путай policy с наличием образа в локальном cache.
- **Тег и digest:** тег может указывать на изменяемый образ; digest фиксирует конкретное содержимое.

## Диагностика

```bash
kubectl describe pod <pod> -n <namespace>
kubectl get pod <pod> -n <namespace> -o jsonpath='{.spec.imagePullSecrets}'
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

В Events ищи `Pulling`, `Pulled`, `Failed`, `ErrImagePull` и `ImagePullBackOff`. Сначала установи, что именно не удалось: разрешить имя, подключиться к registry, пройти аутентификацию, найти tag/digest или скачать layer. Не удаляй Pod вслепую: контроллер обычно создаст его снова, а причина останется.

Для проверки доступа к registry на Node используй утверждённые средства диагностики и не выводи credentials в терминал или логи.

## Связанные заметки

- [Pod и контейнер](pod-vs-container.md)
- [Диагностика Pod через kubectl](../07-cluster-operations/kubectl-debug.md)
- [ImagePullBackOff lab](../../labs/troubleshooting/imagepullbackoff.md)
