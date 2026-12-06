# Локальная Kubernetes-лаборатория на kubeadm

Это основной способ запуска практических работ репозитория. Мы собираем **одиночный Kubernetes-кластер kubeadm на одной Ubuntu Server VM**: один Linux-узел выполняет роль Control Plane и одновременно принимает обычные workload Pods.

Для первого этапа не нужны отдельные VM под Control Plane и Worker. Это не HA-кластер и не имитация нескольких узлов: это один настоящий Linux-узел с установленными containerd, kubelet и компонентами Kubernetes.

## Что получится

- одна VM с Ubuntu Server 24.04 LTS;
- containerd как CRI runtime;
- Kubernetes v1.37, установленный через kubeadm;
- Flannel как CNI;
- kubectl и Helm для управления кластером;
- отдельный kubeconfig для подключения из WSL2 или с другой машины;
- NodePort для доступа к учебным приложениям.

## 1. Создай одну Ubuntu VM

Для ноутбука с 16 ГБ RAM начни с такой конфигурации:

| Ресурс | Значение |
|---|---:|
| ОС | Ubuntu Server 24.04 LTS, x86-64 |
| vCPU | 4 |
| RAM | 6 ГБ (если возможно — 8 ГБ) |
| Диск | 50 ГБ, динамический |
| Сеть | Bridged / сетевой мост, если доступен |

Размещай виртуальный диск на диске с достаточным свободным местом (например, D:), а не на почти заполненном системном диске.

Установить можно через Hyper-V или VirtualBox — используй тот гипервизор, который доступен в твоей редакции Windows и корректно работает на компьютере. Для простого доступа к API Kubernetes и NodePort VM должна иметь IP-адрес, доступный с Windows/WSL. При сетевом мосте проверь, что VM получила адрес в локальной сети:

```bash
ip -br address
ip route
```

Если сетевой мост в твоей сети недоступен, сначала оставь кластер доступным из консоли VM; настройку доступа с Windows можно выполнить отдельно. Не открывай Kubernetes API или NodePort в интернет.

Во время установки Ubuntu создай обычного пользователя с правами sudo. Дальнейшие команды выполняй в терминале этой VM.

## 2. Подготовь Linux-узел

Обнови пакеты:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ca-certificates curl gpg apt-transport-https
```

Задай понятное имя узла:

```bash
sudo hostnamectl set-hostname k8s-lab
```

### Отключи swap

Для стандартной конфигурации kubelet swap должен быть отключён:

```bash
sudo swapoff -a
swapon --show
```

Вторая команда не должна показывать активных swap-разделов или swap-файлов.

Чтобы swap не включался после перезагрузки, открой `/etc/fstab` и закомментируй строку, которая подключает swap:

```bash
sudo nano /etc/fstab
```

Не удаляй остальные записи из `/etc/fstab`.

### Загрузи необходимые модули ядра

```bash
cat <<'EOF' | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

Настрой сетевые параметры ядра:

```bash
cat <<'EOF' | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system
```

Проверь:

```bash
lsmod | grep -E 'overlay|br_netfilter'
sysctl net.ipv4.ip_forward
```

Ожидаемое значение `net.ipv4.ip_forward` — `1`.

## 3. Установи и настрой containerd

Kubernetes использует Container Runtime Interface (CRI), чтобы запускать контейнеры Pod. В этой лаборатории runtime — **containerd**. Один только Docker Engine не является CRI runtime для kubelet.

Установи containerd из репозитория Ubuntu:

```bash
sudo apt update
sudo apt install -y containerd
```

Создай конфигурацию containerd:

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
```

Включи использование systemd cgroup driver:

```bash
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
```

Проверь, что параметр изменился:

```bash
grep -n 'SystemdCgroup' /etc/containerd/config.toml
```

Для стандартной конфигурации containerd должен использоваться встроенный CRI plugin. Не добавляй его в список отключённых plugins.

Перезапусти и включи сервис:

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd --no-pager
```

Статус должен быть `active (running)`.

## 4. Установи kubeadm, kubelet и kubectl

В инструкции зафиксирована ветка Kubernetes **v1.37**. Репозитории Kubernetes публикуются отдельно для каждой minor-версии.

Добавь официальный apt-репозиторий:

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Установи компоненты:

```bash
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

kubeadm version
kubelet --version
kubectl version --client
```

Пакеты Kubernetes помечены как held, чтобы обычное обновление Ubuntu не обновило их неожиданно. Обновление Kubernetes выполняется отдельно и по процедуре, а не как обычный `apt upgrade`.

Включи kubelet:

```bash
sudo systemctl enable kubelet
```

До инициализации кластера kubelet может перезапускаться или находиться в состоянии ожидания — это нормально.

## 5. Инициализируй кластер

Сначала посмотри IP-адреса VM:

```bash
ip -br -4 address
ip route
```

Выбери IPv4-адрес интерфейса, по которому к VM будет обращаться твой компьютер. Не используй `127.0.0.1`. Если VM имеет несколько сетевых интерфейсов, не выбирай адрес NAT-интерфейса случайно.

Выполни инициализацию, подставив адрес VM вместо `<VM_IP>`:

```bash
sudo kubeadm init \
  --apiserver-advertise-address=<VM_IP> \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock
```

Команда скачает необходимые образы и создаст Control Plane. Это может занять несколько минут.

Если команда завершилась ошибкой, не запускай `kubeadm init` многократно поверх частично созданного кластера. Сначала изучи сообщение ошибки и состояние служб.

### Настрой kubectl для пользователя

После успешного завершения `kubeadm init` выполни от обычного пользователя VM:

```bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"

kubectl get nodes -o wide
kubectl get pods -A
```

На этом этапе Node может быть `NotReady`, а CoreDNS — не запущен. Это ожидаемо до установки CNI.

## 6. Установи CNI — Flannel

CNI отвечает за Pod networking: без сетевого плагина Pods на узлах не смогут нормально взаимодействовать, а CoreDNS не станет Ready.

Для этой лаборатории используем Flannel. Его Pod CIDR должен совпадать с параметром `--pod-network-cidr`, который передали в `kubeadm init`: `10.244.0.0/16`.

Установи манифест из конкретного релиза Flannel:

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/download/v0.28.11/kube-flannel.yml
```

Проверь системные Pods и узел:

```bash
kubectl get pods -n kube-flannel -o wide
kubectl get pods -n kube-system -o wide
kubectl get nodes -o wide
```

Дождись, пока Flannel, CoreDNS и остальные системные Pods перейдут в состояние Running, а Node — в Ready. Если этого не произошло, смотри логи Flannel и kubelet, а не применяй второй CNI поверх первого.

## 7. Разреши запускать обычные Pods на единственном узле

По умолчанию kubeadm устанавливает на Control Plane taint `node-role.kubernetes.io/control-plane:NoSchedule`. Он не позволяет планировать на Control Plane обычные workload Pods.

Поскольку в нашей лаборатории узел всего один, снимем этот taint:

```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

Это осознанное упрощение для одноузловой учебной машины. В production Control Plane обычно изолируют от обычных workloads.

Проверь результат:

```bash
kubectl get nodes -o wide
kubectl describe node
kubectl get pods -A
```

## 8. Подключи репозиторий и запускай лаборатории

Репозиторий можно клонировать прямо в VM или в WSL2. Если работаешь из WSL2, установи там Git, kubectl и Helm, а затем скопируй kubeconfig с VM.

На VM создай отдельную копию kubeconfig для передачи:

```bash
cp "$HOME/.kube/config" "$HOME/k8s-lab-admin.conf"
chmod 600 "$HOME/k8s-lab-admin.conf"
```

Из WSL2 (замени имя пользователя и IP на свои):

```bash
mkdir -p ~/.kube
scp <LINUX_USER>@<VM_IP>:~/k8s-lab-admin.conf ~/.kube/k8s-lab.conf
chmod 600 ~/.kube/k8s-lab.conf

export KUBECONFIG="$HOME/.kube/k8s-lab.conf"
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

Файл `admin.conf` предоставляет административные права cluster-admin. Не отправляй его другим людям, не добавляй в Git и не храни в общей папке.

Склонируй репозиторий в WSL2:

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/ArsMen1/k8s-lab-notes.git
cd k8s-lab-notes
```

Перед применением манифестов читай README конкретной лаборатории. Не применяй весь каталог `Manifests/` целиком: в нём есть намеренно сломанные примеры и упражнения с разными предпосылками.

Для проверки приложения payments-api следуй отдельной инструкции и применяй ресурсы в указанном там порядке.

## 9. Доступ к NodePort и Ingress

NodePort открывает порт на IP-адресе узла. Для payments-api используется порт `30080`, для Traefik Ingress — `30081` (HTTP) и `30443` (HTTPS).

Если VM доступна по сети с адресом `<VM_IP>`, обращаться к приложениям можно так:

- `http://<VM_IP>:30080` — пример NodePort;
- `http://<VM_IP>:30081` — Traefik HTTP;
- `https://<VM_IP>:30443` — Traefik HTTPS.

Порты должны быть разрешены в firewall VM и доступны только из доверенной локальной сети. Не публикуй их в интернет.

Подробная последовательность установки Traefik, создания Ingress и TLS Secret — в [лаборатории Ingress + TLS](../ingress/README.md).

## 10. Что ограничено в одноузловом кластере

Один узел — это намеренно выбранная стартовая конфигурация, а не полноценная модель production-кластера.

На нём можно изучать:

- устройство Control Plane и работу kubelet;
- Pods, Deployments, Services, ConfigMaps, Secrets;
- probes, rollout, requests/limits, QoS и OOMKilled;
- RBAC, namespaces, DNS, CNI и базовую диагностику;
- PV/PVC и локальное хранение;
- Ingress, TLS, Helm и большинство прикладных лабораторий.

Но нельзя достоверно отработать:

- отказ Worker Node при сохранении доступности кластера;
- распределение реплик между несколькими узлами;
- межузловую сеть и node-to-node troubleshooting;
- реальную отказоустойчивость Control Plane;
- поведение topology spread и node affinity на нескольких узлах.

Когда конкретная лаборатория потребует несколько узлов, добавим второй Linux-узел и подключим его через `kubeadm join`. Не нужно создавать его заранее.

## Диагностика узла

Полезные команды на VM:

```bash
sudo systemctl status containerd kubelet --no-pager
sudo journalctl -u kubelet -n 100 --no-pager
sudo ctr plugins ls
sudo ctr -n k8s.io containers list
sudo ctr -n k8s.io tasks list
ip route
ip link
df -h
free -h
swapon --show
```

Для просмотра состояния Kubernetes из WSL2:

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
kubectl describe node
```

## Полезные официальные материалы

- [kubeadm: установка инструментов](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [kubeadm: создание кластера](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Flannel: установка в Kubernetes](https://github.com/flannel-io/flannel/blob/master/Documentation/kubernetes.md)
- [Kubernetes: Node](https://kubernetes.io/docs/concepts/architecture/nodes/)
