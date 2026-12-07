# Сетевые политики Calico

Calico умеет применять стандартные Kubernetes NetworkPolicy и предоставляет собственные policy resources с дополнительными возможностями. Важно различать API, которым описывают правила, и dataplane, который фактически блокирует или разрешает пакеты.

## Kubernetes NetworkPolicy и Calico NetworkPolicy

| Возможность | Kubernetes NetworkPolicy | Calico NetworkPolicy |
|---|---|---|
| Область действия | Pod в namespace | Calico endpoints; область зависит от типа policy |
| Направления | Ingress и egress | Ingress и egress |
| Порядок правил | Разрешающие правила объединяются; deny как отдельное действие не задаётся | Есть порядок и действия, зависящие от ресурса |
| Дополнительные selectors | Namespace и Pod selectors, IPBlock | Расширенные selectors и Calico resources |
| Cluster-wide policy | Нет отдельного cluster-scoped NetworkPolicy API | Есть GlobalNetworkPolicy |
| Host endpoints | Не предназначен для host firewall | Поддерживает HostEndpoint policy |

Kubernetes NetworkPolicy — стандартный API и переносимый способ описания базовой Pod-сегментации. Calico NetworkPolicy и GlobalNetworkPolicy — расширения конкретного сетевого решения.

## Основные Calico resources

- NetworkPolicy (projectcalico.org/v3) — policy, ограниченная namespace.
- GlobalNetworkPolicy — cluster-scoped policy, может применяться к workload и host endpoints.
- GlobalNetworkSet / NetworkSet — наборы IP/CIDR с labels для использования в selectors.
- HostEndpoint — представление сетевого интерфейса Node/host для применения host policy.

У Calico есть дополнительные понятия, включая tiers и order. Не переноси их семантику на стандартный Kubernetes NetworkPolicy: это разные API и модели обработки правил.

## Как работает enforcement

1. Kubernetes API принимает объект policy.
2. Calico controllers и агенты получают обновление желаемого состояния.
3. Felix вычисляет правила для подходящих endpoints.
4. Felix программирует правила в dataplane Node.
5. Dataplane проверяет пакеты на соответствие policy.

Точный механизм зависит от dataplane и версии. Наличие policy object ещё не доказывает, что нужное правило успешно установлено на каждом узле.

## Диагностика блокировки

Начни со стандартных Kubernetes объектов:

~~~bash
kubectl get networkpolicy -A
kubectl describe networkpolicy <name> -n <namespace>
kubectl get pods -n <namespace> --show-labels
kubectl get namespaces --show-labels
~~~

Затем проверь Calico resources и состояние node agents:

~~~bash
kubectl get networkpolicies.crd.projectcalico.org -A
kubectl get globalnetworkpolicies.crd.projectcalico.org
kubectl get pods -A -o wide | grep calico
~~~

Названия API resource могут отличаться в зависимости от CRD и способа доступа к Calico API. Сверяйся с kubectl api-resources.

Для расследования зафиксируй:
- source Pod, destination Pod/Service и фактические IP;
- направление блокировки (source egress, destination ingress или host policy);
- namespace и labels на момент инцидента;
- все подходящие Kubernetes и Calico policies;
- dataplane и состояние Felix на исходной/целевой Node.

Не добавляй временное allow all и не удаляй policy для «проверки» в рабочем кластере. Сначала воспроизведи сценарий в изолированной среде и выясни, какое правило должно разрешать поток.

## Связанные материалы

- [Kubernetes NetworkPolicy: базовая семантика](../../14-networkpolicy/README.md)
- [Lab: NetworkPolicy блокирует DNS или application traffic](../../../labs/troubleshooting/networkpolicy-block.md)

## Источники

- [Calico NetworkPolicy](https://docs.tigera.io/calico/latest/reference/resources/networkpolicy)
- [GlobalNetworkPolicy](https://docs.tigera.io/calico/latest/reference/resources/globalnetworkpolicy)
- [Kubernetes Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
