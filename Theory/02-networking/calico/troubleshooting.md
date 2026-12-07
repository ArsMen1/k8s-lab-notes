# Диагностика Calico

Цель диагностики — определить слой проблемы: создание Pod network sandbox, IPAM, node-level agent, маршрутизация между Node, dataplane или policy enforcement.

Не начинай с перезапуска calico-node, удаления Pod или изменения маршрутов. Сначала собери состояние и локализуй неисправность.

## 1. Определи способ установки и namespace

В operator-based установке компоненты часто находятся в calico-system, а Tigera Operator — в tigera-operator. При manifest-based установке calico-node часто находится в kube-system.

~~~bash
kubectl get pods -A -o wide | grep -E 'calico|tigera'
kubectl get daemonsets,deployments -A | grep -E 'calico|tigera'
kubectl get tigerastatus
kubectl api-resources | grep -i calico
~~~

Tigerastatus относится к Operator. Если Operator не используется, отсутствие этого ресурса не обязательно является ошибкой.

## 2. Pod не получает IP или sandbox не создаётся

~~~bash
kubectl describe pod <pod> -n <namespace>
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
kubectl get pods -A -o wide | grep calico
~~~

Ищи ошибки CNI ADD/DEL, IPAM allocation, недоступность datastore/API и ошибки настройки интерфейса. Определи Node, на которой создавался Pod, и изучи логи соответствующего calico-node.

~~~bash
kubectl logs -n <calico-namespace> <calico-node-pod> -c calico-node --since=30m
~~~

Namespace и имя контейнера уточняй по фактическому Pod.

## 3. Pod на одной Node доступны, между Node — нет

Такой симптом часто указывает на межузловую маршрутизацию или underlay firewall.

1. Проверь Node IP и базовую IP-связность между узлами.
2. Посмотри маршруты на source и destination Node: ip route.
3. Выполни ip route get <remote-pod-ip> на source Node.
4. Определи режим: BGP native routing, VXLAN, IP-in-IP или другой вариант.
5. Проверь нужный протокол: TCP 179 для BGP, UDP 4789 для VXLAN или IP protocol 4 для IP-in-IP.
6. Если используется BGP, проверь peer state через calicoctl node status.

Не проверяй BGP как обязательное условие, если кластер работает в режиме без BGP.

## 4. BGP не устанавливает сессию

Проверь:
- IP reachability между соседями;
- firewall/security group для TCP 179 в обоих направлениях;
- правильность Node IP и BGP peer configuration;
- нет ли устаревших Node resources и несуществующих peers;
- совпадают ли настройки AS number и адреса соседей.

Read-only команды:

~~~bash
calicoctl node status
kubectl get nodes -o wide
kubectl get bgppeers.crd.projectcalico.org -o yaml
kubectl get bgpconfigurations.crd.projectcalico.org -o yaml
~~~

Если BGP не используется, отсутствие BGP peers ожидаемо.

## 5. Policy блокирует трафик

Проверь одновременно Kubernetes NetworkPolicy и Calico policy resources. Установи, какое правило выбирает source/destination endpoint и какое направление ограничено. Убедись, что Felix на обеих Node здоров и policy state применён.

См. [отдельную заметку о политиках](network-policy.md) и [общую лабораторию NetworkPolicy](../../../labs/troubleshooting/networkpolicy-block.md).

## 6. Состояние компонентов и сбор диагностики

~~~bash
kubectl get pods -n <calico-namespace> -o wide
kubectl describe pod <calico-node-pod> -n <calico-namespace>
kubectl logs -n <calico-namespace> <calico-node-pod> -c calico-node --since=30m
~~~

При наличии calicoctl и доступа к host environment можно собрать диагностический архив:

~~~bash
sudo calicoctl node diags
~~~

Архив может включать сетевую конфигурацию и сведения о хосте. Перед отправкой проверь его содержимое и удали чувствительные данные согласно правилам организации.

## 7. Симптом → вероятный слой

| Симптом | Что проверять в первую очередь |
|---|---|
| Pod остаётся в ContainerCreating, ошибка CNI | CNI plugin, calico-node, IPAM, доступ к datastore |
| Pod IP не выделяется | IPPool, исчерпание адресов, IPAM allocation |
| Связь внутри Node есть, между Node нет | routing, overlay, firewall, BGP (если включён) |
| Связь есть, но часть потоков блокируется | Kubernetes/Calico policies, Felix, dataplane |
| calico-node NotReady | readiness details, Felix health, BIRD/BGP только если используется |
| После изменения маршрутов пропала связность | route table, BGP advertisements, underlay и MTU |

## Официальные материалы

- [Troubleshooting and diagnostics](https://docs.tigera.io/calico/latest/operations/troubleshoot/troubleshooting)
- [Troubleshooting commands](https://docs.tigera.io/calico/latest/operations/troubleshoot/commands)
- [Felix configuration and health](https://docs.tigera.io/calico/latest/reference/resources/felixconfig)
