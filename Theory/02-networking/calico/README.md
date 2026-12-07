# Calico в Kubernetes

Calico — сетевой и security-проект для Kubernetes. В типичной установке он предоставляет CNI-интеграцию, Pod networking и enforcement сетевых политик. В зависимости от конфигурации Calico также управляет маршрутами между узлами и интегрируется с внешней маршрутизируемой сетью.

Calico — не один бинарник и не один способ маршрутизации. Его поведение складывается из нескольких независимых решений:

- **CNI** подключает Pod к сети при создании sandbox.
- **IPAM** выделяет Pod IP из настроенных пулов адресов.
- **Dataplane** на узле реализует пересылку пакетов и применение политик.
- **Routing / encapsulation** определяет, как узлы доставляют пакеты друг другу.
- **Policy engine** применяет правила к workload- и, при соответствующей настройке, host-endpoints.

Поэтому фраза «в кластере установлен Calico» ещё не говорит, используется ли BGP, VXLAN, IP-in-IP, eBPF или iptables.

## Маршрут изучения

1. [Архитектура и компоненты](architecture.md)
2. [Сеть и маршрутизация](networking-and-routing.md)
3. [IPAM и адресные пулы](ipam.md)
4. [Политики Calico](network-policy.md)
5. [Диагностика](troubleshooting.md)

## Calico и Kubernetes networking

Kubernetes задаёт сетевую модель Pod и API-объекты Service/NetworkPolicy, но не предписывает единственную реализацию Pod network. CNI-плагин подключает Pod к сети, а dataplane реализует пересылку трафика.

- [Путь трафика Service → EndpointSlice → Pod](../network-traffic-path.md) — общая модель Kubernetes.
- [NetworkPolicy](../../14-networkpolicy/README.md) — стандартный Kubernetes API и его семантика.
- [DaemonSet](../../01-workloads/daemonset-explained.md) — почему node-level агенты обычно запускаются на каждой подходящей Node.

## Установка: что проверить до применения манифестов

Для Kubernetes используют установку через Tigera Operator либо manifest-based installation. Выбирай способ по официальной документации конкретной версии Calico и Kubernetes; не смешивай CRD, Operator и manifests из разных релизов.

До установки согласуй:

1. **Pod CIDR.** Диапазон должен быть совместим с IPPool Calico и не пересекаться с Node CIDR, Service CIDR, VPN и корпоративными маршрутами.
2. **Режим сети.** Реши, нужен ли native routing с BGP или overlay (VXLAN/IP-in-IP).
3. **Dataplane.** Уточни требования к ядру Linux, netfilter/eBPF, kube-proxy и поддерживаемым версиям.
4. **Firewall.** Открой необходимые протоколы выбранного режима: например, TCP 179 для BGP, UDP 4789 для VXLAN; IP-in-IP — это IP protocol 4, а не TCP/UDP-порт.
5. **Текущий CNI.** Не устанавливай второй CNI поверх работающего без отдельного плана миграции.

Официальные инструкции: [Quickstart](https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart), [Requirements](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements).

## Ограничение учебного стенда

Основной учебный кластер этого репозитория использует Flannel. Эти материалы объясняют Calico как отдельную реализацию и не предполагают, что команды или Calico CRD доступны в текущем стенде. Для практики Calico потребуется отдельный кластер с заранее выбранной версией и конфигурацией.

## Источники

- [Component architecture](https://docs.tigera.io/calico/latest/reference/architecture/overview)
- [Determine best networking option](https://docs.tigera.io/calico/latest/networking/determine-best-networking/)
- [Quickstart](https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart)
- [Calico для сети в Kubernetes — Habr](https://habr.com/ru/companies/flant/articles/485716/) — историческая вводная статья; команды и параметры сверяй с актуальной документацией.
