# Pod и Container: устройство Pod и чтение манифеста

## 1. Что такое Pod

**Pod (под)** — минимальная единица размещения Kubernetes. Именно Pod планировщик назначает на Node, а kubelet на этой Node обеспечивает его запуск и жизненный цикл.

Pod создаёт общую среду для одного или нескольких тесно связанных контейнеров:

- контейнеры Pod всегда размещаются на одной Node;
- используют общее сетевое пространство: один IP-адрес и общий набор портов;
- могут подключать общие тома, если они объявлены в Pod и смонтированы в нужные контейнеры.

Обычно приложение запускается по модели **один основной контейнер на Pod**. Несколько контейнеров нужны, когда процессы должны работать рядом и тесно взаимодействовать, например приложение и sidecar для проксирования или сбора телеметрии.

Контейнеры при этом не становятся одним контейнером: у каждого свои образ, процесс, файловая система, переменные окружения и настройки. Общими являются только ресурсы, которые предоставляет Pod, например сеть и подключённые к нескольким контейнерам тома.

## 2. Pod и Container: разные уровни

Полезно разделять две сущности:

| Pod | Container |
|---|---|
| Единица размещения и управления в Kubernetes | Среда запуска процесса или процессов |
| Получает IP и размещается на одной Node | Использует сетевое пространство Pod |
| Объявляет тома и общие настройки | Подключает нужные тома через `volumeMounts` |
| Задаёт правила размещения и общую политику перезапуска | Описывает образ, команду, окружение и настройки конкретного контейнера |

В Pod может быть несколько контейнеров, но каждый из них описывается отдельно. Поэтому настройки всего Pod и настройки контейнера находятся на разных уровнях манифеста.

## 3. Как создаётся и запускается Pod

Для Pod, созданного через Deployment, упрощённая цепочка выглядит так:

1. **Deployment controller** следит за количеством реплик и создаёт Pod из шаблона `spec.template`.
2. **kube-apiserver** принимает объект Pod и сохраняет его желаемую конфигурацию в `etcd`.
3. **kube-scheduler** выбирает подходящую Node и назначает Pod на неё.
4. **kubelet** на выбранной Node получает назначенный Pod, подготавливает его окружение и управляет его жизненным циклом.
5. **Container Runtime** (например, containerd) по запросам через CRI создаёт и запускает контейнеры.

Если Pod создаётся напрямую, без Deployment или другого workload-контроллера, первый шаг отсутствует.

Коротко о ролях: API Server хранит состояние объекта, Scheduler выбирает Node, kubelet реализует Pod на Node, а runtime запускает контейнерные процессы.

## 4. Из чего состоит объект Pod

Pod — обычный Kubernetes API-объект. Его манифест имеет стандартную верхнеуровневую структуру:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payments-api
  labels:
    app: payments-api
spec:
  containers:
    - name: app
      image: nginx:1.30
```

| Поле | Назначение |
|---|---|
| `apiVersion` | Версия API, через которую описан объект |
| `kind` | Тип объекта — здесь `Pod` |
| `metadata` | Имя, namespace, labels, annotations и другие метаданные |
| `spec` | Желаемая конфигурация: что должно быть запущено и в каких условиях |
| `status` | Текущее состояние, которое Kubernetes сообщает об объекте |

Обычно в YAML, который отправляют в Kubernetes, задают `metadata` и `spec`. Поле `status` формируется и обновляется Kubernetes; его читают при диагностике, а не задают как желаемую конфигурацию.

### 4.1. Что находится внутри `spec`

`spec` описывает Pod целиком. В нём есть как список контейнеров, так и параметры, которые относятся ко всему Pod.

| Поле | За что отвечает |
|---|---|
| `containers` | Основные контейнеры Pod — их должно быть как минимум один |
| `initContainers` | Контейнеры инициализации; обычные init-контейнеры выполняются до основных |
| `ephemeralContainers` | Временные контейнеры для диагностики уже работающего Pod |
| `volumes` | Объявление томов, которые могут подключать контейнеры |
| `restartPolicy` | Общая политика перезапуска контейнеров Pod: `Always`, `OnFailure` или `Never` |
| `serviceAccountName` | ServiceAccount, от имени которого работает Pod |
| `nodeSelector`, `affinity`, `tolerations` | Условия и предпочтения размещения Pod на Node |
| `securityContext` | Общие настройки безопасности на уровне Pod |
| `imagePullSecrets` | Секреты для доступа к приватным container registry |
| `terminationGracePeriodSeconds` | Время на штатное завершение Pod перед принудительной остановкой |

Это обзор часто встречающихся полей, а не полный перечень Pod API.

### 4.2. Где находится описание контейнера

`spec.containers` — массив внутри `spec`. Каждый его элемент описывает отдельный контейнер:

```yaml
spec:
  containers:
    - name: app
      image: example.com/payments-api:1.8
    - name: metrics
      image: example.com/metrics-exporter:1.2
```

Здесь `app` и `metrics` — два разных контейнера одного Pod. У каждого собственные настройки запуска. Это не отдельные Kubernetes-объекты: они являются частью спецификации Pod.

## 5. Что настраивается у контейнера

В `spec.containers[]` описывается, **что именно запустить и как должен работать конкретный контейнер**. Ниже — основные поля, которые полезно узнавать при чтении манифестов и диагностике. Это краткий справочник, а не полное описание Container API.

| Группа | Поля | Назначение |
|---|---|---|
| Идентификация и образ | `name`, `image`, `imagePullPolicy` | Имя контейнера, используемый образ и правило его загрузки |
| Рабочая среда | `workingDir` | Рабочая директория процесса внутри контейнера |
| Запуск | `command`, `args` | Команда и аргументы; соответствуют переопределению ENTRYPOINT и CMD образа |
| Конфигурация | `env`, `envFrom` | Переменные окружения напрямую или из ConfigMap/Secret |
| Сеть | `ports` | Документирует порты, которые приложение использует в контейнере |
| Ресурсы | `resources` | CPU и memory requests/limits |
| Данные | `volumeMounts`, `volumeDevices` | Подключение файловых томов и блочных устройств |
| Состояние | `startupProbe`, `readinessProbe`, `livenessProbe` | Проверки запуска, готовности принимать трафик и необходимости перезапуска |
| Безопасность | `securityContext` | Пользователь, capabilities, read-only root filesystem и другие настройки безопасности контейнера |
| Жизненный цикл | `lifecycle` | Действия при событиях запуска и остановки, например `postStart` и `preStop` |

Несколько важных нюансов:

- **`command` и `args`.** Если они не заданы, используются настройки запуска из образа. Kubernetes не запускает команду автоматически через shell: для `&&`, перенаправлений и других shell-конструкций явно указывай, например, `sh -c`.
- **`ports`.** Поле `containerPort` само по себе не запускает listener, не открывает firewall и не создаёт Service. Для доступа к приложению обычно нужен отдельный Service.
- **`resources`.** Requests учитываются при планировании Pod; limits задают ограничения для соответствующих ресурсов. Превышение memory limit может привести к OOMKilled, а достижение CPU limit — к throttling.
- **`volumeMounts`.** Сам том объявляется на уровне Pod в `spec.volumes`, а место подключения задаётся внутри конкретного контейнера.
- **Probes.** Их конфигурация находится в контейнере, а проверки выполняет kubelet на Node. Readiness, liveness и startup решают разные задачи.
- **`securityContext`.** Может быть задан и на уровне Pod, и на уровне контейнера. Container-level настройки относятся к конкретному контейнеру; часть параметров может переопределять общие значения.
- **`lifecycle`.** Hook `preStop` не заменяет обработку SIGTERM приложением и должен укладываться в grace period Pod.

В Container API есть и менее часто используемые поля, например `stdin`, `stdinOnce`, `tty`, `terminationMessagePath`, `terminationMessagePolicy`, `resizePolicy`, а также container-level `restartPolicy` и `restartPolicyRules`. Последние зависят от версии Kubernetes и доступности соответствующих возможностей API. Для точных типов и ограничений сверяйся с [Container API reference](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/#Container).

Подробности по отдельным механизмам вынесены в профильные заметки:
- [Health probes](./health-probes.md) — назначение, настройка и диагностика проверок.
- [Volumes](../05-storage/volumes.md) — типы томов и их жизненный цикл.
- [CPU throttling и ресурсы](../04-scheduling-and-resources/cpu-throttling.md) — requests, limits и влияние CPU limit.

## 6. Пример: как поля Pod и контейнера связаны между собой

Это учебный пример, показывающий расположение полей. Значения, образ, ConfigMap и проверки нужно адаптировать под конкретное приложение.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payments-api
  labels:
    app: payments-api
spec:
  restartPolicy: Always
  containers:
    - name: app
      image: registry.example.com/payments/api:1.8.2
      ports:
        - name: http
          containerPort: 8080
      env:
        - name: LOG_LEVEL
          value: "info"
      envFrom:
        - configMapRef:
            name: payments-api-config
      resources:
        requests:
          cpu: "250m"
          memory: "256Mi"
        limits:
          cpu: "1"
          memory: "512Mi"
      volumeMounts:
        - name: app-data
          mountPath: /var/lib/app
      readinessProbe:
        httpGet:
          path: /ready
          port: http
        periodSeconds: 5
  volumes:
    - name: app-data
      emptyDir: {}
```

Как читать пример:

1. `restartPolicy` и `volumes` находятся на уровне Pod.
2. `image`, `ports`, `env`, `resources`, `volumeMounts` и `readinessProbe` относятся к контейнеру `app`.
3. Том `app-data` объявлен в Pod, но подключён к файловой системе контейнера через `volumeMounts`.
4. `containerPort: 8080` не создаёт Service — сетевой доступ настраивается отдельными объектами.

## 7. Другие виды контейнеров в Pod

Не все контейнеры Pod находятся в `spec.containers`:

- **`spec.initContainers`** — выполняются до обычных контейнеров. Обычный init container должен успешно завершиться, прежде чем начнётся следующий этап запуска.
- **Sidecar-контейнер** в современной модели Kubernetes описывается как init container с `restartPolicy: Always`: он запускается в последовательности init containers, но продолжает работать вместе с приложением.
- **`spec.ephemeralContainers`** — временные контейнеры для диагностики уже существующего Pod. Это не обычный способ запуска приложения.

Не путай `spec.restartPolicy` Pod и container-level `restartPolicy`. У init container значение `Always` задаёт sidecar-поведение. Индивидуальная политика перезапуска обычных контейнеров и `restartPolicyRules` доступны не во всех версиях Kubernetes — перед использованием проверь версию кластера и feature gates.

Подробнее: [Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/), [Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) и [Ephemeral Containers](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/).

## 8. Как читать Pod при troubleshooting

При диагностике последовательно смотри на желаемую конфигурацию и фактическое состояние:

| Что проверяешь | Где искать |
|---|---|
| Образ, команда, переменные, probes, ресурсы | `.spec.containers[]` |
| Тома Pod | `.spec.volumes[]` |
| Состояние и рестарты контейнеров | `.status.containerStatuses[]` |
| Общее состояние Pod и назначенную Node | `.status.phase`, `.spec.nodeName` |
| Причины ошибок и события | `kubectl describe pod`, Events |

Полезные команды чтения:

```bash
# Убедиться, что kubectl смотрит в нужный кластер
kubectl config current-context

# Посмотреть Pod целиком: spec и status
kubectl get pod payments-api -o yaml

# Вывести имена контейнеров и их образы
kubectl get pod payments-api \
  -o jsonpath='{range .spec.containers[*]}{.name}{"  "}{.image}{"\n"}{end}'

# Посмотреть состояние контейнеров и события
kubectl describe pod payments-api

# Посмотреть логи конкретного контейнера
kubectl logs payments-api -c app
```

Важно: `.spec` показывает желаемую конфигурацию, а `.status` — наблюдаемое Kubernetes состояние. Например, описание контейнера находится в `.spec.containers[]`, а информация о реально созданном экземпляре — в `.status.containerStatuses[]`.

## Официальная документация

- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) — назначение Pod и совместная работа контейнеров.
- [Pod API reference](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/) — поля Pod и вложенных объектов, включая Container.
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) — жизненный цикл и перезапуски.
- [Define a Command and Arguments for a Container](https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/) — `command` и `args`.
