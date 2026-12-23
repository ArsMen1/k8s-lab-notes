# Практика: ServiceAccount, JWT и RBAC через kubectl

Цель — создать отдельную identity, получить для неё краткоживущий ServiceAccount token, выдать минимальные права через ClusterRoleBinding и проверить реальный доступ к API.

> **Безопасность:** выполняй команды только в одноразовом учебном кластере, например kind или Minikube. Создание namespace, ClusterRole и ClusterRoleBinding меняет состояние кластера. Не запускай их в production. Не публикуй JWT, не вставляй его в тикеты и не сохраняй в Git.

## 1. Убедись, что выбран учебный кластер

```bash
kubectl config current-context
kubectl cluster-info
```

Если контекст не тот — остановись. Не продолжай, пока не переключишься на учебный кластер.

## 2. Создай namespace и ServiceAccount

```bash
kubectl create namespace sa-rbac-lab
kubectl create serviceaccount pod-reader -n sa-rbac-lab
kubectl get serviceaccount pod-reader -n sa-rbac-lab
```

ServiceAccount — identity, а не пользовательская учётная запись и не набор разрешений. Само создание ServiceAccount не даёт ему специальных прав.

## 3. Создай минимальный ClusterRole

Разрешим только просмотр Pod и чтение их логов. Не включаем Secrets, exec, изменения workload или другие ресурсы.

```bash
kubectl create clusterrole pod-reader   --verb=get,list,watch   --resource=pods,pods/log
```

Проверь правило:

```bash
kubectl describe clusterrole pod-reader
```

ClusterRole сам по себе никому не выдаёт права. Он только описывает набор разрешений.

## 4. Свяжи ClusterRole с ServiceAccount

```bash
kubectl create clusterrolebinding pod-reader-binding   --clusterrole=pod-reader   --serviceaccount=sa-rbac-lab:pod-reader
```

**Важно:** ClusterRoleBinding выдаёт разрешения в scope всего кластера. В данном примере ServiceAccount сможет читать Pod и их логи во всех namespace.

Если нужен доступ только в одном namespace, вместо ClusterRoleBinding используй RoleBinding. Он может ссылаться на ClusterRole, но ограничит действие binding своим namespace:

```bash
kubectl create rolebinding pod-reader-binding   --clusterrole=pod-reader   --serviceaccount=sa-rbac-lab:pod-reader   -n sa-rbac-lab
```

Не создавай одновременно оба binding в этом упражнении: выбери один вариант. Для проверки разницы сначала используй ClusterRoleBinding, а затем в отдельном чистом упражнении сравни с RoleBinding.

## 5. Проверь разрешения RBAC

Impersonation проверяет решение authorizer для указанной identity. Текущий пользователь должен иметь право impersonate ServiceAccount.

```bash
kubectl auth can-i get pods -A \
  --as=system:serviceaccount:sa-rbac-lab:pod-reader

kubectl auth can-i get pods/log -n default \
  --as=system:serviceaccount:sa-rbac-lab:pod-reader

kubectl auth can-i create deployments -n default \
  --as=system:serviceaccount:sa-rbac-lab:pod-reader

kubectl auth can-i get secrets -n default \
  --as=system:serviceaccount:sa-rbac-lab:pod-reader
```

Ожидается: `yes` для чтения Pod и Pod logs; `no` для создания Deployment и чтения Secrets. Если impersonation запрещён, это ограничение текущей identity, а не доказательство ошибки созданного binding.

## 6. Получи краткоживущий JWT ServiceAccount

В современных Kubernetes не нужно создавать вручную Secret типа `kubernetes.io/service-account-token` для обычного получения токена.

```bash
kubectl create token pod-reader -n sa-rbac-lab --duration=10m
```

Команда запрашивает токен через TokenRequest API. Фактический срок действия может быть ограничен настройками API Server; запрошенные 10 минут не являются гарантией ровно такого TTL.

Не выводи токен в общий терминал/запись экрана и не копируй его в документацию. Для следующего шага сохрани его временно в переменной текущей shell-сессии:

```bash
read -rsp 'ServiceAccount token: ' TOKEN
echo
```

Вставь токен в скрытый prompt. Не включай shell tracing (`set -x`).

## 7. Проверь запрос к API именно с этим токеном

Команда ниже использует текущий kubeconfig для адреса API Server и TLS-настроек, но передаёт ServiceAccount JWT вместо credentials текущего пользователя:

```bash
kubectl --token="$TOKEN" get pods -A
kubectl --token="$TOKEN" get secrets -n default
```

Ожидается: список Pod доступен, запрос Secrets завершается отказом в доступе (обычно Forbidden). Если в кластере нет Pod, успешный пустой список тоже является корректным результатом.

После проверки очисти переменную:

```bash
unset TOKEN
```

Не добавляй токен в kubeconfig через `kubectl config set-credentials` для этого упражнения: так секрет останется в файле kubeconfig, пока его отдельно не удалить. Не передавай токен в URL или query string.

## 8. Диагностика типовых проблем

| Симптом | Что проверить |
|---|---|
| `Unauthorized` / 401 | Токен истёк, неверная audience, токен не для этого API Server или не прошёл authentication |
| `Forbidden` / 403 | Authentication прошла, но нет нужного RBAC-разрешения; проверь binding, subject, verb, resource и namespace |
| `kubectl auth can-i --as=...` возвращает ошибку | У текущего пользователя может не быть права impersonate |
| Pod читаются только в одном namespace | Возможно, использован RoleBinding, а не ClusterRoleBinding |
| Токен перестал работать | Получи новый через `kubectl create token`; не рассчитывай на постоянный JWT |

Для расследования:

```bash
kubectl get serviceaccount pod-reader -n sa-rbac-lab
kubectl get clusterrole pod-reader
kubectl get clusterrolebinding pod-reader-binding -o yaml
kubectl auth can-i get pods -A \
  --as=system:serviceaccount:sa-rbac-lab:pod-reader
```

Не отправляй JWT в онлайн-декодеры. JWT payload обычно лишь Base64URL-кодирован и не зашифрован.

## 9. Уборка учебных объектов

Только после завершения упражнения и только в том же одноразовом учебном кластере.

Если использовал основной вариант с ClusterRoleBinding:

```bash
kubectl delete clusterrolebinding pod-reader-binding
kubectl delete clusterrole pod-reader
kubectl delete namespace sa-rbac-lab
```

Если вместо него выбрал RoleBinding, удали RoleBinding **до** удаления namespace, затем удали ClusterRole и namespace:

```bash
kubectl delete rolebinding pod-reader-binding -n sa-rbac-lab
kubectl delete clusterrole pod-reader
kubectl delete namespace sa-rbac-lab
```

## Что важно запомнить

- ServiceAccount — identity; права задаются отдельно через RoleBinding или ClusterRoleBinding.
- `kubectl create token` выдаёт краткоживущий ServiceAccount JWT через TokenRequest API.
- ClusterRole описывает permissions; ClusterRoleBinding связывает их с субъектом на уровне кластера.
- RoleBinding ссылается на Role или ClusterRole, но ограничивает выдачу прав своим namespace.
- 401 обычно указывает на проблему authentication; 403 — на authorization, хотя точный источник отказа нужно подтвердить.
- Для production выбирай минимальные permissions и короткоживущие токены; не используй `cluster-admin` как workaround.

Официальная документация:
- [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
- [RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [kubectl create token](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_token/)
