# Liveness, Readiness и Startup Probes

Probes — периодические проверки контейнера, которые выполняет kubelet. По результатам Kubernetes может пометить Pod как неготовый для обычного Service-трафика или завершить контейнер при устойчивом провале liveness/startup.

Важно: **Running не означает Ready**, а успешная probe не доказывает, что весь пользовательский сценарий приложения работает.

## 1. Три типа probes

### Readiness — можно ли направлять трафик?

Readiness показывает, готов ли контейнер обслуживать запросы прямо сейчас.

При провале:
1. Контейнер продолжает работать.
2. Pod получает Ready=False (если нет других причин, влияющих на готовность).
3. EndpointSlice controller исключает IP Pod из обычных endpoints всех соответствующих Services.
4. После восстановления readiness Pod может вернуться в балансировку.

Readiness выполняется в течение всего жизненного цикла контейнера. Она полезна при старте, прогреве кэша, временной перегрузке или временной невозможности обслуживать запросы.

Не проверяй бездумно все внешние зависимости: массовое исключение реплик из балансировки может перегрузить оставшиеся Pod. Включай в readiness только те зависимости, недоступность которых действительно означает, что экземпляр не способен корректно обслуживать запросы.

### Liveness — нужно ли перезапустить контейнер?

Liveness обнаруживает состояние, при котором процесс запущен, но приложение не может самостоятельно восстановить работу: например, deadlock или необратимое зависание.

После заданного числа последовательных неудач kubelet завершает контейнер. Дальнейшее поведение определяется restartPolicy Pod: при Always или OnFailure контейнер будет перезапущен, при Never автоматического перезапуска не будет.

Liveness не должна проверять доступность каждой внешней системы (БД, Kafka, HTTP API). Если зависимость временно недоступна, перезапуск всех экземпляров может усилить аварию. Обычно liveness отвечает на вопрос «может ли сам процесс продолжать работу?», readiness — «может ли он сейчас обслуживать трафик?».

### Startup — завершилась ли инициализация?

Startup предназначена для приложений с долгим или нестабильным временем запуска.

Пока startup probe не завершилась успешно, kubelet не запускает liveness и readiness этого контейнера. Если startup не проходит заданное число раз подряд, контейнер завершается; перезапуск зависит от restartPolicy.

После первого успешного startup дальнейшие проверки выполняются по liveness и readiness. Startup не является периодической проверкой готовности на протяжении всей работы приложения.

## 2. Виды проверок

| Handler | Что проверяется | Важные особенности |
|---|---|---|
| httpGet | HTTP(S)-ответ endpoint | Успешный статус — 200–399; HTTPS probe не проверяет сертификат сервера |
| tcpSocket | Удалось ли открыть TCP-соединение | Проверяется порт, а не корректность протокола или бизнес-логики |
| exec | Код завершения команды внутри контейнера | Ноль — успех; команда создаёт дополнительную нагрузку |
| grpc | gRPC Health Checking Protocol | Стабильно с Kubernetes v1.27; приложение должно реализовать стандартный health service |

### HTTP

~~~yaml
httpGet:
  path: /health/live
  port: http
  scheme: HTTP
~~~

- port может быть числом или именем объявленного container port.
- path задаёт путь; по умолчанию используется /.
- scheme — HTTP или HTTPS; по умолчанию HTTP.
- httpHeaders позволяет передать заголовки, например Host.
- host меняет адрес назначения; для виртуального хоста обычно правильнее задать Host через httpHeaders.
- Ответы 200–399 считаются успешными. Неожиданный redirect может скрыть ошибку маршрутизации; проверяй фактический endpoint.

### TCP

TCP probe успешна, если соединение с портом устанавливается. Это не доказывает, что приложение отвечает на запросы корректно. Проверка выполняется kubelet со стороны Node, поэтому Service DNS-имя нельзя использовать как адрес, который kubelet должен разрешить.

### Exec

~~~yaml
exec:
  command:
    - /bin/sh
    - -c
    - test -s /tmp/app-ready
~~~

Используй только если образ содержит необходимые бинарные файлы. Частые тяжёлые команды или скрипты могут создавать заметную нагрузку, особенно при большом количестве Pod.

### gRPC

~~~yaml
grpc:
  port: 50051
  service: readiness
~~~

Приложение должно реализовать gRPC Health Checking Protocol. Для gRPC probe:
- порт задаётся числом, именованные порты не поддерживаются;
- нельзя задать произвольный hostname;
- встроенная probe не предоставляет настройки аутентификации;
- по умолчанию используется plaintext-соединение.

Открытого TCP-порта gRPC-сервера недостаточно: нужен корректный health service.

## 3. Параметры и расчёт времени

| Параметр | Назначение | По умолчанию |
|---|---|---:|
| initialDelaySeconds | Пауза перед началом проверок | 0 s |
| periodSeconds | Интервал между проверками | 10 s |
| timeoutSeconds | Максимальное время одной проверки | 1 s |
| failureThreshold | Число последовательных ошибок до failure | 3 |
| successThreshold | Число последовательных успехов для восстановления после failure | 1 |
| terminationGracePeriodSeconds | Время graceful termination после провала liveness/startup | Наследуется от Pod |

Ограничения:
- periodSeconds, timeoutSeconds и failureThreshold должны быть не меньше 1.
- successThreshold должен быть не меньше 1.
- Для liveness и startup successThreshold должен быть равен 1.
- Для readiness successThreshold может быть больше 1.
- initialDelaySeconds не заменяет startup probe, если время запуска существенно меняется.

### Оценка окна Startup Probe

Приближённая оценка допустимого времени запуска:

**failureThreshold × periodSeconds**

Например, failureThreshold: 30 и periodSeconds: 10 дают около 300 секунд. Это практическая оценка, а не точный дедлайн: влияют длительность проверки, планирование kubelet и момент первого запуска.

Не увеличивай окно наугад. Сначала измерь нормальное и пиковое время старта, затем добавь разумный запас.

## 4. Пример конфигурации

Иллюстративный шаблон для приложения, которое слушает HTTP на порту 8080. Пути должны реально существовать и иметь описанную семантику в самом приложении.

~~~yaml
containers:
  - name: api
    image: example.invalid/payments-api:1.0.0
    ports:
      - name: http
        containerPort: 8080

    startupProbe:
      httpGet:
        path: /health/startup
        port: http
      periodSeconds: 10
      timeoutSeconds: 2
      failureThreshold: 30

    livenessProbe:
      httpGet:
        path: /health/live
        port: http
      periodSeconds: 10
      timeoutSeconds: 2
      failureThreshold: 3

    readinessProbe:
      httpGet:
        path: /health/ready
        port: http
      periodSeconds: 5
      timeoutSeconds: 2
      failureThreshold: 3
      successThreshold: 2
~~~

Это фрагмент контейнера, а не самостоятельный манифест. example.invalid — демонстрационный адрес, не готовый к запуску образ.

Логика endpoint:
- /health/startup: инициализация завершена;
- /health/live: процесс способен продолжать работу;
- /health/ready: экземпляр способен принимать пользовательские запросы.

Иногда один endpoint допустим для нескольких probes, но только если его семантика подходит каждой из них. Разделение endpoint помогает не смешивать «процесс жив» и «экземпляр готов обслуживать запросы».

## 5. Production pitfalls

### Ложные срабатывания Liveness

При высокой нагрузке endpoint проверки отвечает медленно, probe достигает timeout, контейнер перезапускается. Оставшиеся реплики получают ещё больше трафика — начинается cascading failure.

Проверь:
- не слишком ли мал timeoutSeconds;
- соответствует ли endpoint назначению liveness;
- не конкурирует ли probe за те же ресурсы, что и пользовательские запросы;
- есть ли корреляция между probe failures, CPU throttling, latency и рестартами.

### Readiness перегружает оставшиеся Pod

Одна реплика становится NotReady, трафик распределяется между меньшим числом экземпляров, они перегружаются и тоже теряют readiness.

Проверь количество Ready Pod, чувствительность readiness к кратковременным сбоям, общие зависимости и запас capacity.

### Liveness проверяет внешнюю зависимость

Если БД временно недоступна, liveness перезапускает приложение, хотя сам процесс исправен. После восстановления БД система получает дополнительную волну подключений и рестартов.

Как правило, зависимость, критичную для обслуживания запроса, отражают в readiness; liveness оставляют проверкой способности самого приложения продолжать работу.

### Startup настроена неверно

Слишком короткое окно вызывает рестарты до завершения инициализации. Слишком длинное окно задерживает обнаружение действительно зависшего старта. Сопоставляй порог с измеренным временем инициализации и логами.

### Endpoint не отражает реальное состояние

HTTP 200 от корневого / может означать только, что веб-сервер отдаёт страницу. Это не гарантирует, что приложение загрузило конфигурацию, подключило обязательные ресурсы или способно обработать API-запрос.

Проверка должна быть дешёвой, предсказуемой и соответствовать назначению конкретной probe.

## 6. Взаимодействие с жизненным циклом контейнера

- Провал readiness сам по себе не перезапускает контейнер.
- Провал liveness или startup после достижения failureThreshold приводит к завершению контейнера.
- Причина завершения и автоматический перезапуск зависят от restartPolicy.
- Для Deployment обычно используется restartPolicy: Always.
- terminationGracePeriodSeconds на уровне probe позволяет переопределить время graceful termination для liveness/startup. Для readiness это поле недопустимо. Возможность стабильна с Kubernetes v1.28.
- Startup probe подавляет liveness и readiness только до первого успешного результата.
- Readiness и liveness не ожидают успеха друг друга, если startup probe не настроена.

Отдельно от probes существует minReadySeconds у Deployment: он задаёт, сколько времени Pod должен оставаться Ready без сбоев, чтобы считаться Available для Deployment. Это не параметр probe.

## 7. Диагностика

Сначала проверь контекст и namespace. Не выполняй изменения в production только ради проверки гипотезы.

~~~bash
# Контекст kubectl
kubectl config current-context

# Состояние Pod и количество рестартов
kubectl get pods -n <namespace> -o wide

# События, состояния контейнеров и probe failures
kubectl describe pod <pod> -n <namespace>

# Фактическая конфигурация probes
kubectl get pod <pod> -n <namespace> -o yaml

# Текущие логи приложения
kubectl logs <pod> -n <namespace> -c <container> --tail=200

# Логи предыдущего экземпляра контейнера после рестарта
kubectl logs <pod> -n <namespace> -c <container> --previous --tail=200

# События namespace
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp

# Состояние Deployment и его шаблон Pod
kubectl get deployment <deployment> -n <namespace> -o yaml

# EndpointSlice конкретного Service
kubectl get endpointslices -n <namespace> \
  -l kubernetes.io/service-name=<service> -o yaml
~~~

Что сопоставлять:
1. Время старта контейнера и время первых probe failures.
2. Unhealthy, Killing, BackOff в Events.
3. restartCount, lastState, state и ready контейнера.
4. Логи приложения до и после рестарта.
5. Количество Ready Pod и адреса в EndpointSlice.
6. CPU throttling, память, latency и ошибки приложения в момент срабатывания.

kubectl describe pod показывает снимок состояния. Отсутствие события в текущем выводе не доказывает, что probe никогда не падала: Events имеют ограниченный срок хранения.

## 8. Практика и связанные материалы

- Лабораторная: [Probe failures — диагностика и исправление](../../labs/troubleshooting/probe-failures.md)
- [Service и EndpointSlice](../02-networking/why-service.md)
- [kubectl debug и диагностика](../05-operations/kubectl-debug.md)

Практический манифест: Manifests/payments-api/deployment.yaml. В нём используются простые HTTP-проверки Nginx на /; это демонстрация механизма probe, а не образец health-check контрактов полноценного платежного приложения.

## 9. Официальная документация

- [Liveness, Readiness и Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Pod API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/)

При использовании полей, зависящих от версии Kubernetes, сверяйся с документацией версии кластера.
