# Производительность хранилища: IOPS, throughput и latency

## Три ключевые характеристики

- **IOPS** — количество операций ввода-вывода в секунду.
- **Throughput** — объём переданных данных за секунду (обычно MiB/s).
- **Latency** — время выполнения операции, часто анализируют p50/p95/p99.

Высокий throughput не гарантирует низкую latency. Мелкие random I/O могут упираться в IOPS, большие последовательные операции — в throughput. Для баз данных особенно важны tail latency и fsync behavior.

## Как storage влияет на приложение

Медленный диск может проявляться как:
- рост времени SQL-запросов и commit;
- рост очередей и числа активных потоков;
- увеличение latency API;
- таймауты health checks и зависшие операции;
- медленное восстановление после рестарта.

Это не доказывает storage bottleneck: нужно сопоставить метрики приложения, Node, CSI и backend в одном временном окне.

## Диагностика на Linux

```bash
iostat -xz 1
vmstat 1
df -hT
df -i
findmnt
```

Утилита `iostat` входит в sysstat. Смотри read/write throughput, IOPS, await/latency и очередь, но учитывай тип устройства и виртуализацию. Значение `%util` не является универсальной оценкой насыщения для NVMe, RAID и сетевых устройств.

## Kubernetes и backend metrics

Сопоставляй:
- Pod/container restarts и application latency;
- Node I/O и filesystem metrics;
- CSI controller/node errors;
- cloud volume IOPS/throughput limits и burst credits;
- backend latency, queue depth и throttling;
- storage capacity/quota.

Названия метрик зависят от драйвера и платформы. Не придумывай универсальные Prometheus metric names: изучи exporter и labels конкретного backend.

## План расследования

1. Зафиксируй интервал и affected PVC/Pod/Node.
2. Сравни проблемный Pod с workload на другом volume/Node, если это безопасно.
3. Проверь, не заполнены ли blocks/inodes и нет ли read-only remount.
4. Сопоставь application p95/p99 с backend latency.
5. Проверь лимиты IOPS/throughput, burst balance и quota.
6. Проверь соседние workloads: noisy neighbor на shared storage.
7. Зафиксируй evidence до изменения класса или миграции данных.

## Нагрузочные тесты

fio и аналогичные инструменты могут повредить данные, если запустить их на рабочем block device или смонтированном каталоге с данными. Тестируй только на отдельном disposable volume, согласовав профиль, размер, время и нагрузку с владельцем платформы.

Официально: [Kubernetes storage concepts](https://kubernetes.io/docs/concepts/storage/), документация конкретного cloud/CSI provider.
