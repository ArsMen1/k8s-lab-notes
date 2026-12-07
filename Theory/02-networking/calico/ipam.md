# IPAM в Calico

IPAM (IP Address Management) отвечает за выделение и освобождение IP-адресов для Pod. Calico CNI plugin может использовать Calico IPAM, который распределяет адреса из настроенных IPPool.

Не путай три диапазона:

- **Node IP** — адрес Kubernetes Node в инфраструктурной сети.
- **Pod IP** — адрес endpoint-а Pod, выделенный сетевым плагином.
- **Service CIDR** — диапазон виртуальных адресов Service, которым управляет Kubernetes Service networking.

Эти диапазоны выполняют разные роли и не должны конфликтовать между собой или с сетями, достижимыми из кластера.

## IPPool

IPPool — Calico resource, описывающий пул адресов для workload endpoint-ов. В нём задаются CIDR и параметры поведения пула, в том числе режим инкапсуляции и NAT для исходящего трафика.

Упрощённый пример ресурса (не применяй без адаптации к адресации и текущей установке):

~~~yaml
apiVersion: projectcalico.org/v3
kind: IPPool
metadata:
  name: default-pool
spec:
  cidr: 10.244.0.0/16
  ipipMode: Never
  vxlanMode: Always
  natOutgoing: true
~~~

Пример иллюстрирует поля API, а не универсальную конфигурацию. Нельзя копировать CIDR, не проверив сеть кластера. Допустимые значения и комбинации сверяй с API reference своей версии.

## Блоки адресов и Node

Для эффективного распределения адресов Calico делит IPPool на меньшие блоки (IPAM blocks) и выделяет блоки Node. Pod на одной Node обычно получают адреса из доступного ей блока, а при необходимости блоки могут перераспределяться.

Это сокращает необходимость координировать выделение каждого адреса через общий механизм. Точный размер блока и поведение allocation зависят от версии и конфигурации.

## Operator-managed и user-managed pools

При установке через Tigera Operator часть сетевой конфигурации задаётся в ресурсе Installation. Operator согласует созданные им IPPool с этим источником конфигурации.

Не редактируй напрямую IPPool, которым управляет Operator: изменение может быть перезаписано reconciliation. Сначала выясни источник настройки и меняй конфигурацию в правильном месте.

## Диагностика IPAM

Начни с read-only проверок:

~~~bash
kubectl get pods -A -o wide
kubectl get nodes -o wide
kubectl get ippools.crd.projectcalico.org -o yaml
kubectl get installation.operator.tigera.io default -o yaml
~~~

Доступность API resource и точные имена зависят от версии и способа установки. Если CRD не найден, проверь зарегистрированные API resources:

~~~bash
kubectl api-resources | grep -i calico
~~~

При проблемах с выдачей IP сопоставь:
- Pod sandbox events и сообщения CNI;
- логи calico-node на Node, где создаётся Pod;
- состояние IPPool и доступный адресный ресурс;
- CIDR в конфигурации Operator и фактический Pod CIDR;
- конфликт адресов с Node/Service/underlay/VPN сетями.

Не удаляй IPAM blocks и не освобождай адреса вручную как первый шаг: это может нарушить соответствие между Pod, endpoint и allocation state.

## Источники

- [Calico IPAM](https://docs.tigera.io/calico/latest/networking/ipam/)
- [IPPool resource](https://docs.tigera.io/calico/latest/reference/resources/ippool)
- [Installation API reference](https://docs.tigera.io/calico/latest/reference/installation/api)
