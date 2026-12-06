# Windows: WSL2, репозиторий и подключение к kubeadm-кластеру

В Windows используем WSL2 как удобный Linux-терминал для Git, kubectl, Helm и работы с заметками. Сам Kubernetes работает **на одной отдельной Ubuntu Server VM**, где kubeadm управляет Control Plane и containerd.

Не нужно создавать отдельные VM под Control Plane и Worker. Для начала достаточно одной Ubuntu VM. WSL2 — это рабочая оболочка на компьютере, а не дополнительный Kubernetes-узел.

Полная инструкция по созданию кластера находится в [setup/kubeadm/README.md](../kubeadm/README.md).

## 1. Установи WSL2 и Ubuntu

Открой PowerShell от имени администратора:

```powershell
wsl --install -d Ubuntu-24.04
wsl --update
wsl --set-default-version 2
wsl --list --verbose
```

Если Ubuntu уже установлена под другим именем, не устанавливай второй дистрибутив без необходимости. Используй существующий. В столбце VERSION должно быть значение `2`.

Запусти Ubuntu из меню Пуск или командой:

```powershell
wsl -d Ubuntu-24.04
```

Если команда не находит дистрибутив, подставь имя из `wsl --list --verbose`.

## 2. Подготовь WSL2

В терминале Ubuntu:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git curl ca-certificates gnupg openssh-client jq dnsutils iproute2
```

Репозиторий будем хранить внутри Linux home, а не в `/mnt/c`:

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/ArsMen1/k8s-lab-notes.git
cd k8s-lab-notes
```

## 3. Установи kubectl и Helm в WSL2

Установи kubectl из официального Kubernetes apt-репозитория. В этой инструкции используется ветка v1.37:

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubectl
kubectl version --client
```

Установи Helm:

```bash
curl -fsSL -o /tmp/get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 /tmp/get_helm.sh
/tmp/get_helm.sh
rm -f /tmp/get_helm.sh

helm version
```

Docker Desktop и kind для основного сценария не нужны.

## 4. Создай одну Ubuntu Server VM с kubeadm

Создай одну VM в Hyper-V или VirtualBox и установи Ubuntu Server 24.04 LTS. Рекомендуемые начальные ресурсы:

- 4 vCPU;
- 6 ГБ RAM (8 ГБ, если Windows и другие приложения позволяют);
- динамический диск 50 ГБ, размещённый на диске с достаточным свободным местом;
- сетевой интерфейс, через который WSL2 сможет обращаться к VM.

Включи SSH Server во время установки Ubuntu либо установи его позже на VM:

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

На VM узнай её адрес:

```bash
ip -br -4 address
```

Выбери адрес, доступный из WSL2. Проверь соединение из WSL:

```bash
ssh <LINUX_USER>@<VM_IP>
```

Если SSH не подключается, сначала проверь сетевой режим VM и доступность адреса. Не продолжай настройку kubeadm, пока WSL2 не может подключиться к VM по SSH.

## 5. Установи Kubernetes на VM

Подключись по SSH:

```bash
ssh <LINUX_USER>@<VM_IP>
```

Затем выполни шаги из разделов 2–7 [инструкции kubeadm](../kubeadm/README.md):

1. подготовь Linux: swap, kernel modules и sysctl;
2. установи и настрой containerd;
3. установи kubeadm, kubelet и kubectl;
4. выполни `kubeadm init`, указав доступный IP VM;
5. установи Flannel;
6. сними taint Control Plane, чтобы на единственном узле запускались учебные Pods.

Все эти действия выполняются **внутри VM**, а не в WSL2.

## 6. Скопируй kubeconfig в WSL2

После успешной настройки кластера на VM выполни:

```bash
cp "$HOME/.kube/config" "$HOME/k8s-lab-admin.conf"
chmod 600 "$HOME/k8s-lab-admin.conf"
```

Выйди из SSH-сессии. В терминале WSL2:

```bash
mkdir -p ~/.kube
scp <LINUX_USER>@<VM_IP>:~/k8s-lab-admin.conf ~/.kube/k8s-lab.conf
chmod 600 ~/.kube/k8s-lab.conf

export KUBECONFIG="$HOME/.kube/k8s-lab.conf"
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

Если команды выполняются в новом окне WSL2, снова установи переменную:

```bash
export KUBECONFIG="$HOME/.kube/k8s-lab.conf"
```

Kubeconfig содержит административные credentials. Не публикуй его, не отправляй другим людям и не добавляй в Git.

## 7. Проверка связи с кластером

Из WSL2:

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

Если `kubectl` не может подключиться к API Server, проверь:

- IP-адрес VM в поле `server:` файла kubeconfig;
- доступность VM по SSH;
- доступность TCP/6443 из WSL2;
- статус kubelet и containerd на VM.

## 8. Доступ к приложениям

Для доступа к NodePort используй IP VM, а не `localhost`:

- `http://<VM_IP>:30080` — пример NodePort payments-api;
- `http://<VM_IP>:30081` — Traefik HTTP;
- `https://<VM_IP>:30443` — Traefik HTTPS.

Если доступ не работает, проверь Service, NodePort и firewall VM. Не открывай эти порты в интернет.

## Важно

- WSL2 — терминал и рабочее место для репозитория; Kubernetes-узел — одна Ubuntu Server VM.
- Для основного маршрута не устанавливай Docker Desktop и kind.
- Не применяй все манифесты репозитория подряд: часть файлов намеренно содержит ошибки для лабораторий.
- Несколько узлов добавим только для упражнений, где они действительно необходимы.
