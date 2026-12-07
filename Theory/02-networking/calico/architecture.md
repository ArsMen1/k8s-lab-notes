# Архитектура Calico

Calico состоит из компонентов, работающих на разных уровнях. Одни запускаются на каждой Node и программируют её сеть, другие координируют состояние всего кластера.

## Упрощённая схема

1. Kubernetes API хранит Pod, Node, Namespace и Kubernetes resources.
2. Tigera Operator (если используется) управляет жизненным циклом компонентов и конфигурацией Calico.
3. kube-controllers наблюдает Kubernetes API и синхронизирует необходимые данные с моделью Calico.
4. Typha (если включён) кэширует состояние и распределяет обновления node-level агентам.
5. Felix на каждой Node получает желаемое состояние и программирует локальный dataplane.

Путь пользовательского пакета — отдельная история: dataplane на Node обрабатывает пакет по уже установленным правилам и маршрутам. Operator и Typha не находятся в пользовательском data path.

## Основные компоненты

| Компонент | Где работает | Ответственность |
|---|---|---|
| calico-node | Обычно DaemonSet на каждой Linux Node | Контейнер/набор процессов, объединяющий node-level функции |
| Felix | На каждой Node | Настраивает интерфейсы, маршруты и правила фильтрации; сообщает состояние |
| CNI plugin | Вызывается runtime при создании/удалении Pod sandbox | Подключает Pod к сети и настраивает endpoint |
| Calico IPAM | Вызывается CNI plugin, если выбран Calico IPAM | Выделяет и освобождает адреса из IPPool |
| kube-controllers | Cluster-level Deployment | Синхронизирует Kubernetes-объекты и Calico state |
| Typha | Обычно Deployment, если включён | Уменьшает число прямых подключений node agents к datastore и раздаёт обновления |
| BIRD | На Node в BGP-based конфигурациях | Устанавливает BGP-сессии и распространяет маршруты |
| confd | В соответствующих BIRD-конфигурациях | Генерирует конфигурацию BIRD |
| Tigera Operator | При operator-based installation | Устанавливает и согласует конфигурацию компонентов |

Не каждый компонент присутствует в любой установке. Например, BIRD не нужен в конфигурациях без BGP, а набор cluster-level компонентов зависит от способа установки и версии.

## Felix — node-level агент

Felix — один из ключевых компонентов Calico. Он работает на Node и приводит её сетевое состояние к желаемому:

- управляет workload-интерфейсами и настройками хоста;
- программирует маршруты к локальным и удалённым endpoint-ам;
- устанавливает правила policy enforcement;
- отслеживает изменения и восстанавливает требуемое состояние;
- публикует состояние и ошибки конфигурации.

Felix не является Kubernetes scheduler и не выбирает Node для Pod. Он настраивает сеть уже назначенного узлу workload.

## CNI и dataplane — не одно и то же

CNI plugin — интерфейс интеграции с container runtime при создании и удалении Pod network sandbox. Он настраивает endpoint и вызывает IPAM.

Dataplane — механизм, который обрабатывает пакеты после настройки сети. В зависимости от платформы и конфигурации Calico может использовать Linux iptables, nftables или eBPF. Поэтому CNI и dataplane нельзя считать синонимами.

## Typha и масштабирование

Без Typha node agents могут получать обновления напрямую из datastore/API. Typha выступает промежуточным слоем: кэширует состояние, устраняет дублирование событий и распределяет обновления клиентам.

Это снижает нагрузку на datastore/API при большом количестве Node. Typha не маршрутизирует пользовательские пакеты и не заменяет Felix.

## BIRD и BGP

BIRD используется в конфигурациях, где Calico распространяет маршруты с помощью BGP. Felix программирует локальные маршруты, а BGP-компонент может анонсировать их другим узлам или внешним маршрутизаторам.

В overlay-конфигурациях и режимах без BGP роль компонентов и путь распространения маршрутов отличаются. Не считай BIRD обязательной частью Calico.

## Что смотреть в кластере

Сначала выясни фактическую схему установки и namespace: operator-based установка часто использует calico-system, manifest-based может использовать kube-system.

~~~bash
kubectl get pods -A -o wide | grep -E 'calico|tigera'
kubectl get daemonsets,deployments -A | grep -E 'calico|tigera'
kubectl get tigerastatus
~~~

Tigerastatus относится к operator-based установке. Если Operator не используется, отсутствие этого ресурса само по себе не является ошибкой.

## Источники

- [Component architecture](https://docs.tigera.io/calico/latest/reference/architecture/overview)
- [Calico architecture overview](https://github.com/projectcalico/calico/blob/master/DESIGN.md)
- [Felix design](https://github.com/projectcalico/calico/blob/master/felix/DESIGN.md)
