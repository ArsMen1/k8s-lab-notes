# Ingress + TLS end-to-end lab

Это backend + Service + Ingress манифесты и локальный self-signed TLS. Для маршрутизации требуется Ingress Controller и соответствующий IngressClass.

## Основной локальный вариант: kubeadm + Traefik

Для основного одноузлового kubeadm-кластера используй [инструкцию Traefik + TLS](../../setup/ingress/README.md): установка pinned Helm chart, NodePort `30081/30443`, сертификат, проверки HTTP/HTTPS и cleanup. В этом варианте манифест Ingress использует класс `traefik`.

Узнай IP Ubuntu VM и обращайся к ней по этому адресу:

- HTTP: `http://<VM_IP>:30081`
- HTTPS: `https://<VM_IP>:30443`

## Другие окружения

Не устанавливай `ingress-nginx` для нового учебного стенда: проект официально выведен из эксплуатации и архивирован 24 марта 2026 года. После этой даты для него не выпускаются исправления ошибок и обновления безопасности. Уже работающие инсталляции продолжают функционировать, но это не делает их подходящим выбором для новой лаборатории.

Для Minikube или другого тестового кластера выбери поддерживаемую Ingress-реализацию и установи её по официальной инструкции конкретного проекта. Либо используй Gateway API с совместимым Gateway controller. Не считай наличие Ingress API в Kubernetes доказательством наличия controller.

Перед применением проверь существующий IngressClass и измени `spec.ingressClassName` в `ingress.yaml` на имя класса выбранной реализации. Убедись, что controller доступен из среды, где будешь выполнять curl. Основной проверенный в рамках этого репозитория учебный путь — kubeadm + Traefik из инструкции выше.

Сведения об уходе Ingress NGINX: [официальное объявление Kubernetes](https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/) и [архивированный репозиторий](https://github.com/kubernetes/ingress-nginx).

## Apply backend

```bash
kubectl apply -f Manifests/ingress/namespace.yaml
kubectl apply -f Manifests/ingress/deployment.yaml
kubectl apply -f Manifests/ingress/service.yaml
kubectl rollout status deployment/web -n lab-p1-ingress
```

## Create test certificate

Не коммить private key. Создай self-signed сертификат локально:

```bash
openssl req -x509 -nodes -days 2 -newkey rsa:2048 \
  -keyout /tmp/lab-p1.key -out /tmp/lab-p1.crt \
  -subj "/CN=app.lab.test" -addext "subjectAltName=DNS:app.lab.test"

kubectl create secret tls app-tls -n lab-p1-ingress \
  --cert=/tmp/lab-p1.crt --key=/tmp/lab-p1.key \
  --dry-run=client -o yaml | kubectl apply -f -
```

Затем примени Ingress:

```bash
kubectl apply -f Manifests/ingress/ingress.yaml
kubectl get ingress -n lab-p1-ingress -o wide
kubectl describe ingress web -n lab-p1-ingress
```

Проверка для kubeadm + Traefik (замени `<VM_IP>` на IP Ubuntu VM):

```bash
curl --resolve app.lab.test:30081:<VM_IP> http://app.lab.test:30081/
curl --resolve app.lab.test:30443:<VM_IP> -k https://app.lab.test:30443/
```

Флаг `-k` допустим только для self-signed учебного сертификата, не как production-настройка. Проверь сертификат отдельно через `openssl s_client`.

## RCA

404: Host/path/class/controller rules. 502/503: Service port, ready endpoints, app listen port и controller logs. TLS error: Secret type/namespace, SAN, expiry, certificate-key pair.

Удаляй только lab-p1-ingress ресурсы после проверки, что namespace не используется другими упражнениями. Удали локальные key/cert из /tmp после занятия.
