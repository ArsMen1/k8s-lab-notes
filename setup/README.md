# Локальная Kubernetes-лаборатория

Здесь собраны способы поднять учебный Kubernetes-кластер на своём компьютере с помощью [kind](https://kind.sigs.k8s.io/).

> Эти настройки создают кластер из Docker-контейнеров **только локально**. Учебные приложения и манифесты автоматически не устанавливаются. Настройки не предназначены для подключения к удалённым кластерам.

## Выбери окружение

- **Windows:** [полная инструкция WSL2: от установки Ubuntu до запуска лабораторий репозитория](wsl/README.md). Она устанавливает WSL2, Docker Desktop integration, Git, kubectl, kind, Terraform, Node.js, Pulumi и Helm, затем создаёт кластер.
- **Linux:** Docker Engine + Bash, затем используй инструкции Terraform/Pulumi или ручной запуск kind.
- **macOS:** Docker Desktop + Bash, затем используй инструкции Terraform/Pulumi или ручной запуск kind.

## Что создаётся

Нужен запущенный Docker Engine (Docker Desktop на Windows/macOS или Docker Engine на Linux) и [kind](https://kind.sigs.k8s.io/).

Создаётся кластер `k8s-lab`: одна control-plane нода и один worker. На control-plane настроены перенаправления: компьютер `8080` → NodePort `30080` для старых NodePort-примеров, а `80/443` → NodePort `30081/30443` для локального Traefik Ingress. Kubeconfig сохраняется отдельно: `setup/.kube/kubeconfig`, поэтому основной kubeconfig не перезаписывается.

## Выбери инструмент

Terraform и Pulumi — **альтернативные** способы создать один и тот же kind-кластер. Для одного кластера используй только один инструмент.

- [Terraform и Pulumi: сравнение](terraform-vs-pulumi.md)
- [Pulumi — запуск кластера на TypeScript](pulumi/README.md)
- [Terraform — запуск кластера](terraform/README.md)

## Запуск вручную через kind

Если хочешь обойти IaC, находясь в каталоге `setup/`:

```bash
mkdir -p .kube
kind create cluster --name k8s-lab --config kind-config.yaml --kubeconfig .kube/kubeconfig
```

## Проверка созданного кластера

Bash (из корня репозитория):

```bash
export KUBECONFIG="$(pwd)/setup/.kube/kubeconfig"
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

PowerShell (из корня репозитория):

```powershell
$env:KUBECONFIG = "$(Get-Location)/setup/.kube/kubeconfig"
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

## Ingress + TLS на локальном kind

Для полноценного локального Ingress с HTTPS, Traefik Controller, host mappings на 80/443, self-signed сертификатом, тестами curl/openssl и cleanup — [отдельная пошаговая лаборатория](ingress/README.md). Она использует отдельные NodePort 30081/30443, чтобы не конфликтовать с существующим payments-api NodePort 30080.

## Удаление

Удаляй кластер командой **того же инструмента, которым он был создан**, из каталога его конфигурации:

- Terraform: `cd setup/terraform && terraform destroy`
- Pulumi: `cd setup/pulumi && pulumi destroy`
- kind напрямую: `kind delete cluster --name k8s-lab --kubeconfig .kube/kubeconfig` (из `setup/`)

Удаление кластера уничтожит локальные Kubernetes-ресурсы в нём. Перед удалением проверь, что выбран правильный кластер и в нём нет данных, которые нужно сохранить.
