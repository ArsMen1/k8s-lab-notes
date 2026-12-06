# Windows: Kubernetes непосредственно в WSL2

В этом варианте **сам Kubernetes работает внутри существующего WSL2 Ubuntu**. Не создаём отдельную Ubuntu Server VM, не устанавливаем Docker Desktop и не используем kind.

Один WSL2-инстанс будет одновременно Kubernetes Control Plane и единственным Worker Node. Это удобная учебная конфигурация, но не официально поддерживаемая production-среда Kubernetes. WSL2 — виртуализированный Linux с сетевой прослойкой Windows; некоторые CNI и сетевые сценарии могут вести себя иначе, чем на обычном сервере.

> Важно для текущего ноутбука: WSL2 ранее показывал около 7,4 GiB доступной Linux памяти. Для одного узла этого может хватить для базовых лабораторий, но запас ограничен. Не запускай одновременно много тяжёлых приложений и Pods. На системном диске C: также мало свободного места — храни репозиторий в Linux home, а перед скачиванием образов проверь свободное место Windows.

## 1. Проверь существующий WSL2

В PowerShell:

```powershell
wsl --version
wsl --list --verbose
```

Убедись, что существующий дистрибутив Ubuntu работает в режиме VERSION 2. Не устанавливай второй Ubuntu, если текущий уже подходит.

Запусти его из PowerShell, подставив точное имя из списка:

```powershell
wsl -d Ubuntu
```

В WSL проверь систему:

```bash
cat /etc/os-release
uname -r
nproc
free -h
df -h /
```

## 2. Включи systemd в WSL

Kubernetes-компоненты должны запускаться как обычные Linux-службы. Проверь конфигурацию:

```bash
cat /etc/wsl.conf 2>/dev/null || true
```

Если в файле уже есть секции или настройки, не затирай их. Добавь или измени только секцию:

```ini
[boot]
systemd=true
```

Открой файл:

```bash
sudo nano /etc/wsl.conf
```

Затем полностью останови WSL из PowerShell:

```powershell
wsl --shutdown
wsl -d Ubuntu
```

Проверь systemd:

```bash
systemctl is-system-running
systemctl --failed
```

Значение `running` — ожидаемый результат. `degraded` не означает автоматический провал: посмотри вывод `systemctl --failed` и убедись, что containerd/kubelet впоследствии смогут запускаться. Если `systemctl` сообщает, что systemd не является PID 1, остановись и исправь конфигурацию WSL.

## 3. Проверь возможности ядра и сети до установки

Выполни диагностические команды:

```bash
printf '\n=== cgroups ===\n'
stat -fc '%T' /sys/fs/cgroup
mount | grep cgroup

printf '\n=== kernel modules ===\n'
lsmod | grep -E 'overlay|br_netfilter|vxlan' || true

printf '\n=== network ===\n'
ip -br address
ip route
iptables --version
iptables -S | head

printf '\n=== swap ===\n'
swapon --show

printf '\n=== memory and disk ===\n'
free -h
df -h /
```

Ожидаемые признаки:
- cgroup v2 обычно отображается как `cgroup2fs`;
- доступен IPv4-адрес на сетевом интерфейсе WSL;
- `iptables --version` завершается без ошибки;
- есть достаточно свободной памяти и диска.

Наличие команды `modprobe` не гарантирует, что модуль поддерживается текущим WSL-ядром. Позже проверь фактическую загрузку `overlay`, `br_netfilter` и `vxlan`. Если необходимые возможности недоступны, не пытайся обходить это случайными настройками — используй отдельную Ubuntu VM для kubeadm.

## 4. Подготовь Ubuntu в WSL

```bash
sudo apt update
sudo apt install -y git curl ca-certificates gpg apt-transport-https   jq dnsutils iproute2 iptables openssh-client
```

Не нужно выполнять `apt upgrade` вслепую: WSL использует собственное ядро, а обновление всех пакетов не является обязательным условием этой лаборатории.

Для Kubernetes отключи swap на время текущего запуска WSL:

```bash
sudo swapoff -a
swapon --show
```

Не редактируй `/etc/fstab` по инструкции для обычной VM: жизненный цикл swap в WSL может управляться конфигурацией WSL на стороне Windows. Если swap снова включается после перезапуска, остановись и разберись с конфигурацией WSL, прежде чем продолжать.

Создай рабочую директорию в Linux home:

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/ArsMen1/k8s-lab-notes.git
cd k8s-lab-notes
```

## 5. Установи Kubernetes

Следуй [общей инструкции kubeadm](../kubeadm/README.md), но учитывай различия для WSL:

1. Устанавливай containerd, kubeadm, kubelet и kubectl непосредственно в этом Ubuntu.
2. Не создавай VM и не настраивай SSH между WSL и VM.
3. Перед инициализацией проверь, что доступны kernel modules и сетевые функции, необходимые выбранному CNI.
4. Для `kubeadm init` используй текущий IPv4 WSL-интерфейса, а не адрес Windows и не `127.0.0.1`.
5. Добавь `localhost` и `127.0.0.1` в дополнительные SAN сертификата API Server, чтобы локальный kubectl мог обращаться к API через loopback.

Получить текущий адрес WSL:

```bash
ip -4 route get 1.1.1.1
```

В выводе найди значение после `src`. Подставь его в команду инициализации из общей инструкции:

```bash
sudo kubeadm init \
  --apiserver-advertise-address=<WSL_IP> \
  --apiserver-cert-extra-sans=localhost,127.0.0.1 \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock
```

После успешного `kubeadm init` настрой kubeconfig как описано в общей инструкции. Затем переключи адрес API Server в локальном kubeconfig на loopback:

```bash
kubectl config set-cluster kubernetes --server=https://127.0.0.1:6443
kubectl get nodes -o wide
```

Если имя кластера в kubeconfig отличается от `kubernetes`, сначала посмотри его командой `kubectl config get-clusters` и используй фактическое имя.

Установи Flannel по инструкции kubeadm и дождись Ready у Node и системных Pods. Если Flannel не может создать интерфейс или Pod networking не работает, сохрани вывод диагностики и не устанавливай поверх него второй CNI.

## 6. Важное ограничение: перезапуск WSL

WSL2 может получить другой внутренний IP после `wsl --shutdown`, перезапуска Windows или изменения сетевого режима. kubeadm и etcd используют адреса, записанные при инициализации. Поэтому смена IP способна нарушить работу control plane, даже если kubeconfig обращается к `127.0.0.1`.

После полного перезапуска WSL проверь:

```bash
ip -br -4 address
systemctl status containerd kubelet --no-pager
kubectl get nodes -o wide
kubectl get pods -A -o wide
```

Если API Server или etcd не запускаются из-за старого адреса, не меняй вручную случайные параметры static Pod. Для первой учебной установки проще пересоздать кластер после сохранения нужных заметок и манифестов. Если тебе нужен кластер, который надёжно переживает частые перезапуски, используй отдельную Linux VM со стабильным адресом.

## 7. Доступ к NodePort и Ingress

Сначала проверяй сервисы из WSL через loopback:

- `http://localhost:30080` — пример NodePort payments-api;
- `http://localhost:30081` — Traefik HTTP;
- `https://localhost:30443` — Traefik HTTPS.

Доступ из Windows обычно может работать через localhost forwarding WSL2, но это зависит от сетевого режима и настроек Windows/WSL. Если браузер Windows не подключается, сначала проверь тот же адрес через `curl` внутри WSL.

Для Ingress с Host `app.lab.test` используй локальную запись hosts, указывающую на `127.0.0.1`, и порт из инструкции Ingress. Для self-signed сертификата предупреждение браузера ожидаемо.

## 8. Проверка и безопасность

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
kubectl get events -A --sort-by=.lastTimestamp
```

Kubeconfig из `~/.kube/config` содержит административные credentials. Не публикуй его, не отправляй другим людям и не добавляй в Git.

Не применяй все манифесты репозитория подряд: часть файлов намеренно содержит ошибки для лабораторий. Перед каждым упражнением читай его README и проверяй текущий context командой `kubectl config current-context`.

## Когда перейти на VM

Используй отдельную Ubuntu Server VM, если:
- Flannel/CNI не работает из-за ограничений WSL networking;
- после перезапуска WSL кластер регулярно теряет работоспособность;
- лаборатория требует стабильного IP, отдельного firewall или независимого отказа узла;
- нужно несколько Kubernetes-узлов и межузловая сеть.

Для VM используй [общую инструкцию kubeadm](../kubeadm/README.md). На первом этапе не нужно заранее создавать несколько VM.
