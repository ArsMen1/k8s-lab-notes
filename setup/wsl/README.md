# Подготовка Kubernetes-лаборатории на Windows через WSL2

Эта инструкция проводит от чистой Windows-машины до рабочего локального кластера из этого репозитория. В результате у тебя будут Ubuntu в WSL2, Docker Desktop, инструменты Kubernetes и возможность запускать лаборатории из `k8s-lab-notes`.

> **Область применения:** Windows 11 или актуальная Windows 10 x64, Ubuntu 24.04 LTS в WSL2 и Docker Desktop с WSL2 backend. Команды установки рассчитаны на Ubuntu. Для macOS/Linux используй общую [инструкцию setup](../README.md), а не этот маршрут.

## Что в итоге будет установлено

- **WSL2 + Ubuntu** — Linux-среда, из которой запускаются команды.
- **Docker Desktop** — Docker Engine; Ubuntu подключается к нему через WSL Integration.
- **Git, curl, OpenSSL** — работа с репозиторием и учебными лабораториями.
- **kubectl + kind** — управление локальным Kubernetes-кластером.
- **Terraform** — первый рекомендуемый способ создать кластер.
- **Node.js + npm + Pulumi** — альтернативный способ создать тот же кластер через TypeScript.
- **Helm** — нужен для лаборатории Ingress/Traefik.

Terraform и Pulumi — альтернативы. Для первого запуска выбери Terraform; Pulumi можно установить и попробовать позже.

## 0. Перед началом: проверь ресурсы и виртуализацию

Для локального кластера с одной control-plane и одной worker-нодой желательно иметь:

- аппаратную виртуализацию, включённую в BIOS/UEFI;
- 4 доступных CPU-потока и не менее 8 ГБ RAM у компьютера;
- свободное место для Ubuntu, Docker-образов и контейнеров. Практически лучше иметь хотя бы 30–40 ГБ свободного места на диске, где будут храниться данные WSL и Docker.

Проверь свободное место в Windows до установки. WSL-дистрибутив и Docker Desktop используют виртуальные диски, которые растут по мере использования. Если системный диск почти заполнен, сначала освободи место или настрой размещение данных на другом диске. Не начинай скачивать Kubernetes-образы на диск, где осталось несколько гигабайт.

## 1. Установи WSL2 и Ubuntu

Открой **PowerShell от имени администратора** и выполни:

```powershell
wsl --install -d Ubuntu-24.04
```

Если команда сообщает, что компоненты уже установлены, это нормально. При необходимости перезагрузи Windows. После установки откроется Ubuntu и попросит создать Linux-имя пользователя и пароль.

Пароль вводится без отображения символов — это нормальное поведение Linux.

Проверь из PowerShell:

```powershell
wsl --update
wsl --set-default-version 2
wsl --set-version Ubuntu-24.04 2
wsl --list --verbose
wsl --status
```

В списке напротив Ubuntu-24.04 в колонке VERSION должна быть цифра `2`. Если дистрибутив уже установлен под другим именем, подставь его фактическое имя вместо `Ubuntu-24.04` в командах `wsl --set-version`, `wsl -d` и при настройке Docker Desktop.

Запусти Ubuntu из меню Пуск или командой:

```powershell
wsl -d Ubuntu-24.04
```

Коротко о файловой системе: каталог `/home/<пользователь>` находится внутри Linux-дистрибутива. Диски Windows доступны в Ubuntu обычно под `/mnt/c`, `/mnt/d` и т. д. Репозиторий для этой лаборатории будем хранить в Linux-домашнем каталоге, а не в `/mnt/c`: так обычно быстрее работают Git, Node.js и операции с большим количеством файлов.

## 2. Установи Docker Desktop и подключи Ubuntu

1. Установи Docker Desktop для Windows с [официальной страницы Docker](https://docs.docker.com/desktop/setup/install/windows-install/).
2. В настройках установки используй WSL 2 backend.
3. Запусти Docker Desktop и дождись состояния **Engine running**.
4. Открой **Settings → General** и проверь, что включён **Use the WSL 2 based engine**.
5. Открой **Settings → Resources → WSL Integration** и включи интеграцию для установленного дистрибутива Ubuntu-24.04.
6. Нажми **Apply & Restart**, если Docker Desktop предложит это сделать.

Не устанавливай параллельно `docker.io` или отдельный Docker Engine внутрь Ubuntu для этого сценария. Здесь Docker Engine предоставляет Docker Desktop, а в Ubuntu мы используем интегрированный Docker CLI.

Вернись в терминал Ubuntu и проверь:

```bash
docker version
docker info
docker run --rm hello-world
```

В `docker version` должны отображаться и Client, и Server. Команда `hello-world` должна скачать и запустить тестовый контейнер. Если команда `docker` не найдена или нет подключения к daemon, проверь WSL Integration и перезапусти Docker Desktop и Ubuntu.

## 3. Подготовь Ubuntu и склонируй репозиторий

Все следующие команды выполняй **в терминале Ubuntu**, если явно не указано иное.

Обнови пакеты и установи базовые утилиты:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y \
  ca-certificates curl wget gnupg lsb-release \
  git openssl jq unzip tar gzip
```

Создай рабочую директорию и склонируй репозиторий:

```bash
mkdir -p ~/projects
cd ~/projects

git clone https://github.com/ArsMen1/k8s-lab-notes.git
cd k8s-lab-notes
```

Убедись, что находишься в корне проекта:

```bash
pwd
git status --short
ls
```

Путь должен оканчиваться на `/projects/k8s-lab-notes`. Если используешь VS Code, можно открыть проект из WSL командой `code .` (при установленном VS Code и расширении WSL).

## 4. Установи kubectl

Команды ниже устанавливают актуальный stable kubectl для Linux x86-64 и проверяют контрольную сумму перед установкой:

```bash
cd /tmp
KUBECTL_VERSION="$(curl -L -s https://dl.k8s.io/release/stable.txt)"
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl.sha256"

echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm -f kubectl kubectl.sha256

kubectl version --client
```

Если проверка SHA256 не завершилась сообщением `kubectl: OK`, не устанавливай скачанный файл — повтори загрузку и выясни причину.

## 5. Установи kind

Для воспроизводимости в этой инструкции используется kind v0.33.0. Команда выбирает бинарный файл под архитектуру текущей Ubuntu:

```bash
case "$(uname -m)" in
  x86_64) KIND_ARCH=amd64 ;;
  aarch64) KIND_ARCH=arm64 ;;
  *) echo "Unsupported architecture: $(uname -m)"; exit 1 ;;
esac

curl -Lo /tmp/kind "https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-${KIND_ARCH}"
chmod +x /tmp/kind
sudo install /tmp/kind /usr/local/bin/kind
rm -f /tmp/kind

kind version
```

kind запускает Kubernetes-ноды как Docker-контейнеры. Поэтому до создания кластера Docker Desktop должен быть запущен и доступен из Ubuntu.

## 6. Установи Terraform

Добавь официальный репозиторий HashiCorp и установи Terraform:

```bash
wget -O- https://apt.releases.hashicorp.com/gpg \
  | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo "$VERSION_CODENAME") main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update
sudo apt install -y terraform

terraform version
```

Terraform — рекомендуемый первый путь создания кластера в этом репозитории.

## 7. Установи Node.js и Pulumi (альтернативный путь)

Этот раздел нужен только если хочешь запускать кластер через Pulumi. В проекте используется TypeScript.

Установи Node.js LTS через nvm:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc

nvm install --lts
nvm use --lts

node --version
npm --version
```

Установи Pulumi CLI:

```bash
curl -fsSL https://get.pulumi.com | sh
export PATH="$HOME/.pulumi/bin:$PATH"

echo 'export PATH="$HOME/.pulumi/bin:$PATH"' >> ~/.bashrc
pulumi version
```

В этой лаборатории используем локальный backend Pulumi, чтобы не требовалась учётная запись Pulumi Cloud:

```bash
pulumi login --local
```

Состояние Pulumi при локальном backend хранится на этой машине в домашнем каталоге пользователя. Не удаляй его, пока не понимаешь, какие ресурсы и stack в нём учтены.

## 8. Установи Helm и дополнительные утилиты для лабораторий

Helm нужен, в частности, для установки Traefik в [лаборатории Ingress + TLS](../ingress/README.md).

```bash
curl -fsSL -o /tmp/get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 /tmp/get_helm.sh
/tmp/get_helm.sh
rm -f /tmp/get_helm.sh

helm version
```

Дополнительные сетевые утилиты пригодятся в упражнениях по DNS и диагностике:

```bash
sudo apt install -y dnsutils iproute2 iputils-ping netcat-openbsd
```

## 9. Проверь инструменты перед созданием кластера

Выполни из Ubuntu:

```bash
docker version
docker info
git --version
kubectl version --client
kind version
terraform version
helm version
node --version
npm --version
pulumi version
```

Если ты не устанавливал Pulumi или Helm, соответствующие проверки можно пропустить, когда эти инструменты не нужны для выбранной лаборатории.

Перед продолжением убедись, что Docker показывает Server и команда `docker info` завершается без ошибки.

## 10. Создай локальный Kubernetes-кластер

В репозитории есть два способа создать кластер. **Используй только один из них для конкретного кластера. Не создавай кластер сначала Terraform, а затем Pulumi поверх того же имени.**

### Вариант A — Terraform (рекомендуемый первый запуск)

```bash
cd ~/projects/k8s-lab-notes/setup/terraform

terraform init
terraform validate
terraform plan
```

Внимательно проверь план. Для создания локального кластера подтверди:

```bash
terraform apply
```

Terraform вызывает установленный `kind` и создаёт кластер `k8s-lab`. Учебные приложения и манифесты автоматически не устанавливаются.

### Вариант B — Pulumi

Если выбираешь Pulumi, перейди в его каталог:

```bash
cd ~/projects/k8s-lab-notes/setup/pulumi

npm install
pulumi stack init dev
pulumi config set clusterName k8s-lab
pulumi preview
pulumi up
```

Проверь preview перед подтверждением. Если stack `dev` уже существует в локальном backend, повторно выполнять `pulumi stack init dev` не нужно — выбери существующий stack командой `pulumi stack select dev`.

## 11. Подключи kubectl к созданному кластеру

Обе реализации сохраняют отдельный kubeconfig в `setup/.kube/kubeconfig`. Из корня репозитория выполни:

```bash
cd ~/projects/k8s-lab-notes
export KUBECONFIG="$PWD/setup/.kube/kubeconfig"

kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

Ожидаемый контекст — `kind-k8s-lab`. Должны появиться две ноды: control-plane и worker. Системные Pods Kubernetes должны перейти в состояние Running.

Переменная `KUBECONFIG` действует только в текущем терминале. Если откроешь новую вкладку Ubuntu, повтори команды из корня репозитория:

```bash
cd ~/projects/k8s-lab-notes
export KUBECONFIG="$PWD/setup/.kube/kubeconfig"
```

Перед любыми командами изменения ресурсов проверяй контекст. Если контекст не `kind-k8s-lab` или файл kubeconfig отсутствует — остановись и разберись с причиной.

## 12. Запускай лаборатории репозитория

Теперь окружение готово. Команды ниже показывают общий принцип; конкретная лаборатория может иметь собственный порядок применения манифестов и prerequisites.

### Пример: payments-api

Из корня репозитория, с установленным `KUBECONFIG`:

```bash
kubectl apply -f Manifests/payments-api/namespace.yaml
kubectl apply -f Manifests/payments-api/configmap.yaml
kubectl apply -f Manifests/payments-api/secret.yaml
kubectl apply -f Manifests/payments-api/service.yaml
kubectl apply -f Manifests/payments-api/deployment.yaml

kubectl -n payments get deploy,rs,pods,svc
```

### Пример: Ingress + TLS

Сначала проверь, что кластер создан с актуальным `setup/kind-config.yaml`, затем следуй [отдельной инструкции Ingress + TLS](../ingress/README.md). Она использует Helm и OpenSSL, устанавливает Traefik и создаёт временный self-signed сертификат.

### Остальные упражнения

- [Карта теории](../../Theory/README.md)
- [Лаборатории](../../labs/)
- [Ручное развёртывание и общие правила](../README.md)

Не применяй все YAML-файлы репозитория одной командой. Внутри есть намеренно сломанные манифесты для troubleshooting, а некоторые упражнения рассчитаны на отдельные namespace или предварительные условия. Читай README конкретной лаборатории и проверяй текущий контекст.

## 13. Удаление кластера

Удаляй кластер тем же инструментом, которым создавал его.

### Если кластер создан Terraform

```bash
cd ~/projects/k8s-lab-notes/setup/terraform
terraform plan -destroy
terraform destroy
```

### Если кластер создан Pulumi

```bash
cd ~/projects/k8s-lab-notes/setup/pulumi
pulumi stack select dev
pulumi preview --diff
pulumi destroy
```

Удаление кластера уничтожает Kubernetes-ресурсы внутри него. Сначала убедись, что в нём нет данных или приложений, которые нужно сохранить.

Не удаляй вручную `setup/.kube/kubeconfig`, Terraform state или каталог Pulumi state как способ «почистить кластер»: сначала используй соответствующий IaC-инструмент, чтобы он корректно удалил созданные ресурсы.

## Частые проблемы

| Симптом | Что проверить |
|---|---|
| `docker: command not found` в Ubuntu | Docker Desktop установлен и включена WSL Integration для нужного дистрибутива |
| `Cannot connect to the Docker daemon` | Docker Desktop запущен, выбран Linux containers mode, WSL Integration включена |
| kind не может скачать node image | Интернет, Docker Desktop, свободное место на диске Docker |
| `kubectl` подключается не туда | `echo "$KUBECONFIG"`, `kubectl config current-context`; используй kubeconfig лаборатории |
| Terraform не находит `kind` | `command -v kind`; проверь, что `/usr/local/bin` есть в PATH |
| Pulumi не находит Node.js | `source ~/.bashrc`, затем `node --version` |
| Нет места на диске | Проверь `df -h` в Ubuntu и свободное место в Windows; проверь расположение данных Docker Desktop |
| Порты 80/443 заняты | Проверь локальные службы Windows/WSL; port mappings описаны в `setup/kind-config.yaml` |

## Полезные команды WSL

Эти команды выполняются **в PowerShell**, не в Ubuntu:

```powershell
wsl --list --verbose
wsl --status
wsl --update
wsl --shutdown
```

`wsl --shutdown` останавливает все запущенные WSL-дистрибутивы. Перед этим сохрани работу в терминалах и останови процессы, которые не должны быть прерваны.

## Официальная документация

- [Установка WSL — Microsoft](https://learn.microsoft.com/windows/wsl/install)
- [Настройка WSL development environment — Microsoft](https://learn.microsoft.com/windows/wsl/setup/environment)
- [Docker Desktop: WSL 2 backend и интеграция](https://docs.docker.com/desktop/features/wsl/)
- [Установка kubectl в Linux — Kubernetes](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
- [kind Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start)
- [Установка Terraform — HashiCorp](https://developer.hashicorp.com/terraform/install)
- [Установка Pulumi CLI](https://www.pulumi.com/docs/install/)
- [Установка Helm](https://helm.sh/docs/intro/install/)
- [Установка nvm](https://github.com/nvm-sh/nvm)
