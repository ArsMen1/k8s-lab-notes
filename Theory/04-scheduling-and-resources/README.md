# Scheduling and Resources

Раздел объединяет две стороны размещения workload: решение Scheduler о том, куда поставить Pod, и ограничения ресурсов, влияющие на возможность запуска и стабильность приложения.

## Scheduling

- [Taints, tolerations и affinity](scheduling-taints-affinity.md)

## Requests, limits и поведение ресурсов

- [Обзор Resources, QoS, OOMKilled и eviction](resources-and-qos.md)
- [CPU throttling](cpu-throttling.md)
- [Memory accounting](memory-accounting.md)
- [Node capacity и allocatable](node-capacity-allocatable.md)
- [Disk I/O performance](disk-io-performance.md)
- [Performance troubleshooting](performance-troubleshooting-normal-resources.md)
- [JVM heap, GC и STW](jvm-heap-gc-stw.md)
- [Thread dumps и deadlocks](thread-dumps-deadlocks.md)

Размещение и ресурсные ограничения взаимосвязаны: Pod может оставаться Pending из-за нехватки allocatable capacity или placement constraints, а уже запущенный Pod — деградировать из-за throttling, memory pressure или eviction. Для масштабирования числа реплик см. [HPA](../10-autoscaling-and-reliability/hpa.md).
