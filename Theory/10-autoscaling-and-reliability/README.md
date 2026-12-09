# Autoscaling and Reliability

Раздел посвящён автоматическому изменению числа реплик и тому, как масштабирование влияет на устойчивость приложения.

## Материалы

- [Horizontal Pod Autoscaler (HPA)](hpa.md)

HPA зависит от корректных resource requests и источника метрик. Перед изучением HPA разберись с [requests/limits и QoS](../04-scheduling-and-resources/resources-and-qos.md), а также с [Observability](../09-observability/README.md). HPA не заменяет capacity planning и не гарантирует, что приложение выдержит рост нагрузки.
