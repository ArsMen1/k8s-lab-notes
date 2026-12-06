# Локальная Kubernetes-лаборатория на kubeadm

Это основная инструкция по созданию одноузлового Kubernetes-кластера через kubeadm. Для Windows основной вариант — запустить команды непосредственно в существующем WSL2 Ubuntu; отдельная VM для первого этапа не требуется. Перед началом обязательно прочитай [инструкцию WSL2](../wsl/README.md): там описаны systemd, ограничения сети, динамический IP и особенности перезапуска.

На обычном Linux-хосте эти шаги выполняются непосредственно на том же компьютере, где установлен Linux: отдельная VM, второй компьютер или выделенный сервер не требуются. Один узел совмещает Control Plane и Worker. Это не HA-кластер и не имитация нескольких узлов. Установка добавляет системные службы и меняет настройки ядра/сети, поэтому для рабочего компьютера учитывай возможное влияние на уже работающие контейнеры и сетевые правила.

**Ограничение:** kubeadm внутри WSL2 — экспериментальная учебная конфигурация, а не официально поддерживаемый production-сценарий. Если CNI или сетевые компоненты не работают, используй отдельную Ubuntu VM.

## Что получится

- один Linux-узел Ubuntu 24.04 LTS (на Windows — WSL2 Ubuntu);
- containerd как CRI runtime;
- Kubernetes v1.37, установленный через kubeadm;
- Flannel как CNI;
- kubectl и Helm для управления кластером;
- отдельный kubeconfig для подключения из WSL2 или с другой машины;
- NodePort для доступа к учебным приложениям.

## 1. Подготовь Linux-узел

Для Windows используй существующий WSL2 Ubuntu и сначала выполни проверки из [инструкции WSL2](../wsl/README.md). Для обычного Linux-сценария используй уже установленный на компьютере Ubuntu 24.04 LTS (или другую поддерживаемую конфигурацию Linux после проверки совместимости). Не нужно устанавливать Linux в отдельную VM, если текущая система подходит и ты готов выделить её под учебный кластер.

Для WSL2 не создавай дополнительную VM: дальнейшие команды выполняй в терминале Ubuntu внутри WSL. На обычном Linux-хосте выполняй их непосредственно на учебной машине.

Для базовых лабораторий желательно иметь не менее 4 CPU и около 6–8 ГБ RAM. В WSL2 фактический лимит памяти может быть ниже; проверь его через `free -h` и не перегружай узел.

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

На обычной Linux-машине настрой постоянное отключение swap в соответствии с её способом управления swap. **В WSL2 не редактируй `/etc/fstab` по этому примеру**: отключи swap командой `sudo swapoff -a` и проверь `swapon --show`. Если swap снова включается после перезапуска WSL, смотри отдельную инструкцию WSL2.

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

Определи IPv4-адрес узла:

```bash
ip -br -4 address
ip route
```

Для WSL2 можно посмотреть адрес исходящего интерфейса командой `ip -4 route get 1.1.1.1` и взять значение после `src`. Не используй адрес Windows и не подставляй `127.0.0.1` в `--apiserver-advertise-address`.

Выполни инициализацию, подставив адрес Linux-узла вместо `<NODE_IP>`:

```bash
sudo kubeadm init \
  --apiserver-advertise-address=<NODE_IP> \
  --apiserver-cert-extra-sans=localhost,127.0.0.1 \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock
```

Дополнительные SAN позволяют обращаться к API Server через loopback при локальной работе. В WSL2 после инициализации настрой kubeconfig на `https://127.0.0.1:6443`, как описано в [инструкции WSL2](../wsl/README.md).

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

Если Kubernetes запущен непосредственно в WSL2, kubeconfig уже находится в этом же Linux-инстансе: настрой его для текущего пользователя и используй локально. После настройки kubeconfig выполни:

```bash
kubectl config set-cluster kubernetes --server=https://127.0.0.1:6443
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

Если имя кластера отличается, узнай его через `kubectl config get-clusters`. Если Kubernetes запущен на отдельной VM, сохрани её kubeconfig в WSL2 и укажи в поле `server:` доступный IP VM.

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

В WSL2 сначала проверяй сервисы из Ubuntu через `localhost`:

- `http://localhost:30080` — пример NodePort;
- `http://localhost:30081` — Traefik HTTP;
- `https://localhost:30443` — Traefik HTTPS.

Для отдельной VM используй её IP-адрес. Не публикуй учебные порты в интернет.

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
