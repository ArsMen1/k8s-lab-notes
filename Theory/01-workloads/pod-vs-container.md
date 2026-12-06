### 🧬 Pod vs Container: Архитектурные различия и запуск

* **Контейнер** — изолированная среда выполнения одного или нескольких процессов. В Kubernetes контейнер описывается через образ и настройки запуска, ресурсов, окружения, томов и проверок состояния.
* **Pod (под)** — минимальная единица размещения Kubernetes. Pod задаёт общую среду для одного или нескольких тесно связанных контейнеров: они запускаются на одной Node, используют общий сетевой namespace (один IP и общий набор портов) и могут подключать общие тома.

В большинстве приложений используется модель **один основной контейнер на Pod**. Несколько контейнеров в одном Pod нужны, когда процессы тесно связаны и должны совместно работать на одной Node, например приложение и sidecar для проксирования или сбора логов.

Важно: контейнеры Pod не превращаются в один общий контейнер. У каждого свой образ, процесс(ы), файловая система контейнера, переменные окружения, ресурсы и настройки контейнера. Общими являются сетевое пространство Pod и только те тома, которые объявлены в Pod и подключены в нужные контейнеры.

#### 🚀 Цепочка создания и запуска Pod

1. **Контроллер** (например, Deployment controller) создаёт Pod из шаблона `spec.template`. Если Pod создан напрямую, контроллера workload может не быть.
2. **kube-apiserver** принимает и сохраняет объект Pod в `etcd`.
3. **kube-scheduler** выбирает подходящую Worker-ноду и назначает Pod на неё.
4. **kubelet** на выбранной Node получает назначенный Pod, подготавливает его окружение и следит за его жизненным циклом.
5. **Container Runtime** (например, containerd) по CRI-запросам kubelet создаёт и запускает контейнеры.

Упрощённо: API Server хранит желаемое состояние, Scheduler выбирает Node, kubelet реализует Pod на Node, а Container Runtime непосредственно запускает контейнерные процессы.

---

## 1. Где находится `spec.containers[]`

Pod — Kubernetes API-объект. У него есть общая структура:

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

Разберём верхний уровень:

| Поле | Назначение |
|---|---|
| `apiVersion` | Версия Kubernetes API, через которую описан объект |
| `kind` | Тип объекта — в примере `Pod` |
| `metadata` | Имя, namespace, labels, annotations и другие метаданные |
| `spec` | Желаемая конфигурация Pod: что и в каких условиях должно быть запущено |
| `status` | Текущее состояние, которое Kubernetes сообщает отдельно от желаемой конфигурации |

Внутри `spec` находится массив `containers`:

```yaml
spec:
  containers:
    - name: app
      image: nginx:1.30
    - name: metrics
      image: example/metrics-exporter:v1
```

Каждый элемент списка — отдельный контейнер. У него собственные настройки. В Pod должен быть указан как минимум один обычный контейнер в `containers`.

> Не путай `spec` Pod и `spec` контейнера. `spec.containers[]` — не отдельный Kubernetes-объект, а список описаний контейнеров внутри Pod.

## 2. Настройки Pod и настройки контейнера — не одно и то же

Часть параметров относится ко всему Pod, а часть — к конкретному контейнеру.

### На уровне Pod (`spec`)

| Поле | За что отвечает |
|---|---|
| `containers` | Основные контейнеры приложения |
| `initContainers` | Контейнеры инициализации, которые обычно выполняются до основных контейнеров |
| `ephemeralContainers` | Временные контейнеры для отладки уже работающего Pod |
| `volumes` | Объявление томов, которые контейнеры могут подключать |
| `restartPolicy` | Политика перезапуска контейнеров Pod: `Always`, `OnFailure` или `Never` |
| `serviceAccountName` | ServiceAccount, от имени которого работает Pod |
| `nodeSelector`, `affinity`, `tolerations` | Ограничения и предпочтения при размещении Pod на Node |
| `securityContext` | Настройки безопасности, применяемые на уровне Pod |
| `imagePullSecrets` | Секреты для доступа к приватным registry |
| `terminationGracePeriodSeconds` | Время, которое Pod получает на штатное завершение перед принудительным завершением |

Это обзор часто встречающихся полей, а не полный список Pod API.

### На уровне контейнера (`spec.containers[]`)

Здесь описывается, **что именно запустить и как должен работать конкретный контейнер**: образ, команда, окружение, ресурсы, точки монтирования, проверки здоровья и настройки безопасности.

## 3. Что можно настроить внутри `spec.containers[]`

Ниже — наиболее важные поля, с которыми регулярно сталкиваются при чтении манифестов и расследовании проблем в production. Не все они обязательны: набор зависит от приложения.

### 3.1. Идентификация и образ

| Поле | Назначение |
|---|---|
| `name` | Имя контейнера внутри Pod. Используется, например, в `kubectl logs -c` и `kubectl exec -c` |
| `image` | Образ, из которого создаётся контейнер |
| `imagePullPolicy` | Правило, определяющее, когда kubelet должен пытаться загрузить образ |
| `workingDir` | Рабочая директория процесса внутри контейнера |

Пример:

```yaml
containers:
  - name: app
    image: registry.example.com/payments/api:1.8.2
    imagePullPolicy: IfNotPresent
    workingDir: /app
```

Для production важно понимать, какой именно образ запущен. Плавающие теги вроде `latest` затрудняют воспроизводимость; предпочтительнее использовать неизменяемые версии или digest, если это соответствует процессу поставки.

### 3.2. Команда и аргументы: `command` и `args`

| Поле | Смысл |
|---|---|
| `command` | Переопределяет `ENTRYPOINT` образа |
| `args` | Переопределяет `CMD` образа или передаёт аргументы команде |

Если эти поля не заданы, используются настройки запуска, определённые в Dockerfile образа.

```yaml
containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c"]
    args: ["echo starting; sleep 3600"]
```

**Важный нюанс:** Kubernetes не запускает `command` автоматически через shell. Если нужны shell-операторы (`&&`, перенаправления, переменные shell и т. п.), явно укажи shell, например `sh -c`.

Частая причина `CrashLoopBackOff` — неверная команда, аргументы или путь к исполняемому файлу.

### 3.3. Переменные окружения: `env` и `envFrom`

| Поле | Назначение |
|---|---|
| `env` | Задаёт отдельные переменные окружения |
| `envFrom` | Загружает набор переменных из ConfigMap или Secret |

Пример:

```yaml
containers:
  - name: app
    image: example/app:v1
    env:
      - name: LOG_LEVEL
        value: "info"
      - name: DATABASE_HOST
        valueFrom:
          configMapKeyRef:
            name: app-config
            key: database-host
    envFrom:
      - secretRef:
          name: database-credentials
```

Секретные значения не следует записывать прямо в манифест или образ. Для чувствительных данных используй Secret и подходящие механизмы управления секретами. Сам по себе Kubernetes Secret не означает, что значение автоматически защищено от любого пользователя с доступом к API.

### 3.4. Порты: `ports`

```yaml
containers:
  - name: app
    image: example/app:v1
    ports:
      - name: http
        containerPort: 8080
        protocol: TCP
```

`containerPort` документирует порт, который приложение ожидает использовать внутри Pod. Это поле **само по себе не запускает listener, не открывает firewall и не создаёт Service**.

Чтобы предоставить доступ к приложению другим Pod или извне, обычно отдельно создают Service, а при необходимости — Ingress или Gateway API.

Поскольку контейнеры одного Pod используют общий сетевой namespace, они не могут независимо слушать один и тот же IP:port/protocol.

### 3.5. Ресурсы: `resources`

```yaml
containers:
  - name: app
    image: example/app:v1
    resources:
      requests:
        cpu: "250m"
        memory: "256Mi"
      limits:
        cpu: "1"
        memory: "512Mi"
```

- **requests** — запрошенные ресурсы, которые Kubernetes учитывает при планировании Pod на Node; для CPU и памяти они также влияют на расчёт QoS.
- **limits** — верхние ограничения для ресурсов, к которым применимы соответствующие механизмы ядра и kubelet.
- Превышение memory limit обычно приводит к завершению контейнера по OOM.
- При достижении CPU limit процесс может испытывать throttling, а не завершаться.

Подробности: [CPU throttling](../12-resources-qos/cpu-throttling.md) и заметки раздела ресурсов.

### 3.6. Подключение томов: `volumeMounts`

Сам том объявляется на уровне Pod в `spec.volumes`, а точка его подключения — внутри конкретного контейнера через `volumeMounts`.

```yaml
spec:
  containers:
    - name: app
      image: example/app:v1
      volumeMounts:
        - name: app-data
          mountPath: /var/lib/app
  volumes:
    - name: app-data
      emptyDir: {}
```

Здесь Kubernetes создаёт том `app-data` для Pod и подключает его в контейнер `app` по пути `/var/lib/app`. Другой контейнер того же Pod сможет использовать этот том, если в его описании также указать соответствующий `volumeMounts`.

Важно различать:
- `spec.volumes` — какие тома существуют для Pod;
- `spec.containers[].volumeMounts` — куда и с какими параметрами том подключён в конкретном контейнере.

Подробности: [Volumes](../09-storage/volumes.md).

### 3.7. Проверки состояния: probes

Внутри описания контейнера задаются три вида проверок:

- `startupProbe` — приложение завершило старт?
- `readinessProbe` — контейнер готов принимать трафик?
- `livenessProbe` — контейнер нужно перезапустить из-за неработоспособности?

Их выполняет kubelet на Node. Они влияют на состояние контейнера и готовность Pod, но решают разные задачи. Неправильно настроенная livenessProbe способна сама вызывать циклические перезапуски приложения.

Подробное объяснение: [Health probes](./health-probes.md).

### 3.8. Контекст безопасности: `securityContext`

`securityContext` внутри контейнера задаёт параметры безопасности именно этого контейнера. Например:

```yaml
containers:
  - name: app
    image: example/app:v1
    securityContext:
      runAsNonRoot: true
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
          - ALL
```

На уровне Pod тоже есть `spec.securityContext`. Это не одно и то же:
- Pod-level `securityContext` задаёт общие настройки безопасности для Pod и его контейнеров там, где это поддерживается.
- Container-level `securityContext` позволяет задать настройки конкретному контейнеру и в ряде случаев переопределяет общие значения.

### 3.9. Жизненный цикл контейнера: `lifecycle`

Через `lifecycle` можно задать действия при событиях жизненного цикла контейнера, например:
- `postStart` — после создания контейнера;
- `preStop` — перед остановкой контейнера.

Пример:

```yaml
containers:
  - name: app
    image: example/app:v1
    lifecycle:
      preStop:
        exec:
          command: ["/bin/sh", "-c", "sleep 5"]
```

Hook `preStop` может использоваться для дополнительной логики перед завершением процесса. Он не заменяет корректную обработку SIGTERM приложением и должен укладываться в grace period Pod.

### 3.10. Другие поля

В Container API есть и дополнительные параметры, которые встречаются реже:

| Поле | Для чего нужно |
|---|---|
| `stdin`, `stdinOnce`, `tty` | Управление stdin и псевдотерминалом |
| `volumeDevices` | Подключение блочных устройств из томов |
| `terminationMessagePath`, `terminationMessagePolicy` | Настройка получения сообщения о завершении контейнера |
| `resizePolicy` | Поведение при изменении выделенных ресурсов контейнера |
| `restartPolicy` | В актуальном Container API может переопределять политику перезапуска для отдельного контейнера; доступность зависит от версии Kubernetes и feature gate |
| `restartPolicyRules` | Дополнительные правила перезапуска контейнера по коду завершения; доступность зависит от версии Kubernetes и feature gate |

Полный перечень и точные типы полей смотри в [официальном Container API reference](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/#Container).

## 4. Собираем картину в одном манифесте

Ниже — учебный пример, который показывает, как поля Pod и контейнера располагаются относительно друг друга. Это не универсальный production-манифест: значения и проверки нужно адаптировать под конкретное приложение.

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
      imagePullPolicy: IfNotPresent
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
      livenessProbe:
        httpGet:
          path: /health
          port: http
        periodSeconds: 10
      securityContext:
        runAsNonRoot: true
        allowPrivilegeEscalation: false
  volumes:
    - name: app-data
      emptyDir: {}
```

Как читать этот пример:
1. `restartPolicy` и `volumes` относятся ко всему Pod.
2. `image`, `ports`, `env`, `resources`, `volumeMounts`, probes и container-level `securityContext` относятся к контейнеру `app`.
3. Том `app-data` объявлен в Pod, но смонтирован в файловую систему контейнера через `volumeMounts`.
4. `containerPort: 8080` не создаёт Service — для сетевого доступа нужен отдельный объект.

## 5. Важные отличия: initContainers и ephemeralContainers

Не все контейнеры Pod находятся в `spec.containers`:

- **`spec.initContainers`** — запускаются до обычных контейнеров. Обычный init container должен успешно завершиться, прежде чем стартует следующий init container и затем приложение.
- **Sidecar-контейнер** в современной модели Kubernetes описывается как init container с `restartPolicy: Always`. Он запускается в порядке init containers, но продолжает работать вместе с основным приложением.
- **`spec.ephemeralContainers`** — временные контейнеры, предназначенные прежде всего для диагностики уже существующего Pod. Это не обычный способ запуска приложения.

Не путай `spec.restartPolicy` Pod с container-level `restartPolicy`. В частности, `restartPolicy: Always` у элемента `initContainers` задаёт sidecar-поведение: такой контейнер продолжает работать вместе с приложением. В новых версиях Kubernetes API также поддерживает индивидуальную политику перезапуска обычных контейнеров и `restartPolicyRules`; перед использованием проверь версию кластера и состояние соответствующей feature gate. Подробности — в официальных материалах [Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/), [Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) и [Ephemeral Containers](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/).

## 6. Как это помогает при troubleshooting

Когда Pod не работает, полезно последовательно смотреть на разные уровни конфигурации:

- **Образ и запуск:** `image`, `imagePullPolicy`, `command`, `args` — проблемы загрузки образа, неверная команда, немедленное завершение процесса.
- **Конфигурация приложения:** `env`, `envFrom`, `volumeMounts` — отсутствующие переменные, неверные ConfigMap/Secret, недоступные файлы.
- **Ресурсы:** `resources.requests/limits` — невозможность размещения, CPU throttling, OOMKilled.
- **Состояние:** `startupProbe`, `readinessProbe`, `livenessProbe` — контейнер не стартует, не становится Ready или перезапускается.
- **Безопасность:** Pod- и container-level `securityContext` — отказ в доступе к файлам, невозможность запуска от нужного пользователя, запрещённые привилегии.
- **Завершение:** `lifecycle`, grace period и обработка SIGTERM — долгий или некорректный shutdown.

Полезные команды для чтения конфигурации:

```bash
# Посмотреть Pod целиком, включая spec и status
kubectl get pod payments-api -o yaml

# Вывести имена контейнеров и их образы
kubectl get pod payments-api \
  -o jsonpath='{range .spec.containers[*]}{.name}{"  "}{.image}{"\\n"}{end}'

# Посмотреть описание, состояние контейнеров и события
kubectl describe pod payments-api

# Посмотреть логи конкретного контейнера
kubectl logs payments-api -c app
```

При диагностике сравнивай **желаемую конфигурацию** в `.spec` с **фактическим состоянием** в `.status`. Например, настройки контейнера находятся в `.spec.containers[]`, а сведения о реально созданных контейнерах — в `.status.containerStatuses[]`.

---

## Официальная документация

- [Pod API reference](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/) — полный перечень полей Pod и Container.
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) — назначение Pod и совместная работа контейнеров.
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) — жизненный цикл и перезапуски.
- [Define a Command and Arguments for a Container](https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/) — `command` и `args`.
