# Сеть и маршрутизация в Calico

Calico может доставлять трафик между Pod разными способами. Выбор зависит от сети организации, требований к маршрутизации и конфигурации Calico. Единственного обязательного режима для всех кластеров нет.

## Два разных вопроса

При разборе сети разделяй:

1. **Как пакет обрабатывается на Node?** Это dataplane: например, iptables, nftables или eBPF.
2. **Как пакет попадает на другую Node?** Это routing/encapsulation: native routing с BGP или overlay, например VXLAN/IP-in-IP.

Dataplane и способ межузловой доставки связаны конфигурацией, но это не одно и то же.

## Native routing и BGP

В native routing режиме Pod IP остаются маршрутизируемыми адресами без дополнительной инкапсуляции между узлами. Чтобы Node знали, куда отправлять трафик к Pod CIDR других Node, Calico может использовать BGP.

Упрощённо:

1. Felix на Node настраивает локальные маршруты к endpoint-ам.
2. BGP-компонент получает маршруты, которые нужно анонсировать.
3. BIRD устанавливает BGP-сессии с соседями и распространяет маршруты.
4. Другие Node или внешние маршрутизаторы получают информацию о доступности Pod CIDR.

BGP может работать между Node (node-to-node mesh), через route reflector или с внешними маршрутизаторами. Внешний BGP не обязателен: топология определяется архитектурой сети.

Преимущество native routing — отсутствие overlay overhead и возможность интегрировать Pod CIDR с физической сетью. Цена — требования к маршрутизации и сетевой инфраструктуре.

## Overlay: VXLAN и IP-in-IP

Overlay добавляет внешний заголовок к пакету, чтобы перенести исходный Pod-пакет между Node через underlay-сеть.

| Режим | Что инкапсулируется | Сетевое требование |
|---|---|---|
| VXLAN | L2 frame внутри UDP/IP | Между узлами должен проходить UDP 4789 (стандартный порт) |
| IP-in-IP | IP-пакет внутри другого IP-пакета | Между узлами должен проходить IP protocol 4 |

Overlay позволяет не объявлять Pod CIDR в физической сети, но добавляет overhead и требования к MTU. Учитывай размер внешних заголовков, чтобы избежать фрагментации или проблем с большими пакетами.

### Cross-subnet

Для поддерживаемых режимов Calico может включать инкапсуляцию только при пересечении L3-подсетей Node. Внутри одной подсети трафик идёт без overlay, а между подсетями — через туннель. Доступность и поведение зависят от режима и версии.

## BGP и VXLAN — разные уровни

Частая ошибка — считать, что VXLAN всегда означает отсутствие BGP, а BGP всегда означает отсутствие overlay. BGP — протокол распространения маршрутов; VXLAN/IP-in-IP — механизмы инкапсуляции. Поддерживаемая комбинация зависит от backend и конфигурации Calico. Проверяй её по актуальной документации.

## Что проверить перед выбором режима

- Есть ли маршрутизируемая связность между Node?
- Может ли underlay пропускать нужные протоколы (TCP 179, UDP 4789 или IP protocol 4)?
- Нужно ли анонсировать Pod CIDR во внешнюю сеть?
- Есть ли ограничения cloud provider, firewall, VPN или security groups?
- Какой MTU поддерживается на пути между узлами?
- Совместимы ли режим и dataplane с версией Calico, ОС и ядром?

## Диагностика маршрута

На Node:

~~~bash
ip -br address
ip route
ip route get <remote-pod-ip>
~~~

Если используется BGP и установлен calicoctl на подходящем хосте:

~~~bash
calicoctl node status
~~~

Смотри, есть ли ожидаемые маршруты к Pod CIDR удалённых Node и установлены ли необходимые BGP-сессии. Не проверяй BGP как обязательное условие, если кластер работает в режиме без BGP.

## Источники

- [Determine best networking option](https://docs.tigera.io/calico/latest/networking/determine-best-networking/)
- [System requirements and network ports](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements)
- [BGP configuration](https://docs.tigera.io/calico/latest/reference/resources/bgpconfig)
- [Troubleshooting and diagnostics](https://docs.tigera.io/calico/latest/operations/troubleshoot/troubleshooting)
