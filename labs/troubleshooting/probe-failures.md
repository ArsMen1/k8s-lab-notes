# Lab: Probe failures — Readiness, Liveness и Startup

**Цель:** расследовать три разных production-инцидента, вызванных некорректной конфигурацией или семантикой probes. Научиться отличать проблему доступности экземпляра от проблемы жизнеспособности процесса и от долгой инициализации.

**Режим:** сначала только read-only диагностика. Исправления и контролируемые эксперименты выполняются исключительно в отдельном учебном кластере с разрешением. Не применяй изменения в production ради проверки гипотезы.

## Правила расследования

1. Зафиксируй текущий kubectl context и namespace.
2. Определи impact: один Pod, часть реплик или весь Service.
3. Собери Events, состояние контейнера, логи и фактический YAML.
4. Сформулируй несколько гипотез и укажи, какие данные подтверждают или опровергают каждую.
5. До изменения конфигурации определи безопасный mitigation и риск побочных эффектов.
6. После исправления проверь не только Ready, но и пользовательские метрики: error rate, latency и доступность.

Не считай Running доказательством работоспособности приложения. Не считай один Event достаточным доказательством root cause.

## Базовый read-only набор команд

Перед выполнением подставь реальные имена и проверь контекст:

~~~bash
kubectl config current-context
kubectl get pods -n <namespace> -o wide
kubectl get deployment <deployment> -n <namespace> -o yaml
kubectl describe pod <pod> -n <namespace>
kubectl get pod <pod> -n <namespace> -o yaml
kubectl logs <pod> -n <namespace> -c <container> --tail=200
kubectl logs <pod> -n <namespace> -c <container> --previous --tail=200
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
kubectl get endpointslices -n <namespace> \
  -l kubernetes.io/service-name=<service> -o yaml
~~~

Проверь:
- startupProbe, readinessProbe, livenessProbe;
- handler: HTTP path/port/scheme/headers, TCP port, exec command или gRPC port/service;
- initialDelaySeconds, periodSeconds, timeoutSeconds;
- failureThreshold, successThreshold;
- terminationGracePeriodSeconds, если задан;
- restartPolicy, время старта, restartCount, container state и Events.

---

## Сценарий A. False-positive Liveness: приложение перезапускается под нагрузкой

### Симптомы

После увеличения трафика растёт latency. Вскоре у нескольких Pod увеличивается restartCount. В Events повторяются сообщения о провале liveness probe и завершении контейнера. Оставшиеся реплики получают больше трафика, и ситуация ухудшается.

### Задача

1. Определи, совпадают ли probe failures с пиками latency или CPU throttling.
2. Проверь timeout, period и failure threshold.
3. Установи, проверяет ли liveness внутреннюю способность процесса работать или зависит от БД/другого сервиса.
4. Определи, не создаёт ли сама probe заметную нагрузку.
5. Объясни, почему рестарты могут усиливать инцидент.

### Гипотезы для проверки

- Endpoint liveness отвечает медленнее заданного timeout при нагрузке.
- Liveness проверяет внешнюю зависимость, временно недоступную для всех реплик.
- Endpoint проверки выполняет тяжёлую операцию или конкурирует за ресурсы с запросами.
- Первопричина находится в CPU throttling, нехватке ресурсов или блокировке потоков, а probe failure — следствие.

### Безопасное исправление

Не увеличивай timeout и failure threshold автоматически. Сначала установи, что именно измеряет endpoint. Если процесс способен продолжать работу, но временно не обслуживает запросы, корректнее отразить это в readiness. Liveness должна обнаруживать состояние, из которого приложение само не восстановится.

В учебной среде можно скорректировать timeout/threshold или семантику endpoint, согласовав значения с измеренной latency. Не отключай liveness без обоснования.

### Verification

- RestartCount перестал расти.
- Liveness не падает при ожидаемом пике нагрузки.
- Readiness исключает экземпляр из трафика, когда он действительно не способен обслуживать запросы.
- Error rate и latency восстанавливаются, оставшиеся реплики не перегружаются.

---

## Сценарий B. Readiness failure: Pod работает, но не получает трафик

### Симптомы

Pod имеет фазу Running, но Ready показывает 0/1. RestartCount не растёт. В Events видны сообщения о failed readiness probe. В EndpointSlice адрес Pod отсутствует среди готовых endpoints либо имеет ready: false.

### Задача

1. Подтверди, что контейнер не перезапускается из-за liveness/startup.
2. Проверь фактический HTTP path, port, scheme и ответ endpoint.
3. Сопоставь readiness failures с логами и состоянием приложения.
4. Проверь, не проверяет ли readiness необязательную внешнюю зависимость.
5. Оцени, сколько реплик осталось Ready и не вызвало ли это перегрузку.

### Гипотезы для проверки

- В probe указан неверный path или port.
- Endpoint возвращает неуспешный HTTP status, хотя основной API может работать.
- Приложение ещё прогревает кэш или загружает конфигурацию.
- Временная проблема зависимости отражена в readiness слишком широко.
- Readiness endpoint сам перегружен или выполняет дорогую проверку.

### Безопасное исправление

Исправь endpoint или его семантику так, чтобы readiness отвечала на вопрос: способен ли этот экземпляр обслуживать запросы, направляемые через Service. Если экземпляр временно не готов, не заставляй kubelet перезапускать его только из-за readiness failure.

### Verification

- Pod становится Ready после восстановления реальной готовности.
- EndpointSlice отражает актуальное состояние.
- Pod исключается из обычного Service-трафика при readiness failure и возвращается после восстановления.
- Количество доступных реплик достаточно для нагрузки.

---

## Сценарий C. Startup Probe misconfiguration: приложение не успевает стартовать

### Симптомы

После релиза приложение дольше обычного загружает данные или выполняет инициализацию. Pod перезапускается до завершения старта. В Events видны startup probe failures; liveness и readiness ещё не успевают начать работу.

### Задача

1. Найди startupProbe и рассчитай приблизительное окно: failureThreshold × periodSeconds.
2. Сопоставь его с фактическим временем инициализации по логам.
3. Проверь, корректен ли endpoint startup и не начинает ли он отвечать успешно до реальной готовности инициализации.
4. Проверь, не задано ли слишком короткое timeout.
5. Объясни, почему увеличение только initialDelaySeconds у liveness не всегда является хорошим решением.

### Гипотезы для проверки

- Startup window меньше реального времени инициализации.
- Endpoint startup проверяет не тот этап жизненного цикла.
- Приложение действительно зависает при инициализации — это не просто медленный старт.
- Timeout слишком мал для фактической операции проверки.

### Безопасное исправление

Настрой startupProbe по измеренному времени нормального и пикового старта с разумным запасом. Не маскируй зависание чрезмерно большим окном. После успешного startup liveness должна обнаруживать последующие необратимые зависания, а readiness — управлять допуском к трафику.

### Verification

- Startup проходит при ожидаемом времени инициализации.
- После успеха начинают работать liveness и readiness.
- Pod становится Ready только после реальной готовности.
- Не возникает бесконечных рестартов при нормальном запуске.

---

## Сводная таблица: как различать симптомы

| Наблюдение | Вероятное направление проверки |
|---|---|
| RestartCount растёт, Event указывает на liveness failure | Liveness, timeout, нагрузка, deadlock |
| RestartCount растёт, startup probe не проходит | Время инициализации, startup endpoint |
| Running, Ready 0/1, рестартов нет | Readiness, endpoint, Service/EndpointSlice |
| Все Pod одновременно NotReady | Общая зависимость, ошибочная probe-конфигурация, общая перегрузка |
| Probe успешна, но пользователи получают ошибки | Health endpoint не отражает пользовательский путь или проблему выше по цепочке |

Таблица задаёт направление расследования, а не готовый диагноз.

## Incident report

Для каждого сценария заполни отчёт:

1. **Impact:** какие пользователи и функции затронуты?
2. **Severity:** насколько серьёзно влияние и почему?
3. **Timeline:** когда начались симптомы, какие события следовали друг за другом?
4. **Evidence:** какие Events, логи, метрики и состояния объектов собраны?
5. **Hypotheses:** какие версии рассматривались и как проверялись?
6. **Root cause:** какая причина подтверждена фактами?
7. **Mitigation:** что безопасно восстановило работоспособность?
8. **Validation:** какими данными подтверждено восстановление?
9. **Prevention:** что изменить в endpoint, конфигурации, мониторинге или релизном процессе?

## Критерии завершения лабораторной

- [ ] Различаю последствия отказа Readiness, Liveness и Startup.
- [ ] Умею читать probe-related Events и связывать их с логами.
- [ ] Могу рассчитать приблизительное окно Startup Probe.
- [ ] Понимаю риск cascading failure из-за агрессивной Liveness.
- [ ] Проверяю EndpointSlice при проблемах Readiness.
- [ ] Не называю гипотезу root cause без подтверждения.
- [ ] Могу предложить mitigation, validation и prevention.

## Связанные материалы

- [Теория: Liveness, Readiness и Startup Probes](../../Theory/01-workloads/health-probes.md)
- [Pod Troubleshooting Toolkit](pod-troubleshooting-toolkit.md)
- [CPU throttling](cpu-throttling.md)
- [Memory incident: OOMKilled или Node MemoryPressure](memory-oom.md)
- [Service без ready endpoints](service-no-endpoints.md)
