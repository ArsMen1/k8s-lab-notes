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

Разрешим просмотр Pod и отдельно — только `get` для subresource `pods/log`. Это важная деталь least privilege: чтение списка Pod и чтение их логов — разные действия.

```bash
kubectl apply -f - <<'YAML'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
YAML
```

Проверь правила:

```bash
kubectl describe clusterrole pod-reader
```

ClusterRole сам по себе никому не выдаёт права. Он только описывает набор разрешений. Здесь `kubectl apply -f -` читает YAML из stdin; никаких файлов в репозитории или на диске создавать не нужно.

## 4. Свяжи ClusterRole с ServiceAccount

```bash
kubectl create clusterrolebinding pod-reader-binding   --clusterrole=pod-reader   --serviceaccount=sa-rbac-lab:pod-reader
```

**Важно:** ClusterRoleBinding выдаёт разрешения в scope всего кластера. В данном примере ServiceAccount сможет читать Pod и их логи во всех namespace.

Если нужен доступ только в одном namespace, вместо ClusterRoleBinding используй RoleBinding. Он может ссылаться на ClusterRole, но ограничит действие binding своим namespace:

```bash
kubectl create rolebinding pod-reader-binding   --clusterrole=pod-reader   --serviceaccount=sa-rbac-lab:pod-reader   -n sa-rbac-lab
```

Не создавай одновременно оба binding с одинаковым именем. Для сравнения сначала проверь ClusterRoleBinding, затем удали его и создай RoleBinding:

```bash
kubectl delete clusterrolebinding pod-reader-binding
kubectl create rolebinding pod-reader-binding \
  --clusterrole=pod-reader \
  --serviceaccount=sa-rbac-lab:pod-reader \
  -n sa-rbac-lab
```

Повтори `kubectl auth can-i get pods -A --as=...`: теперь ожидается `no`, потому что RoleBinding не даёт доступ в другие namespace. Проверка в `sa-rbac-lab` должна вернуть `yes`. Чтобы следующие шаги лабораторной шли по основному сценарию с кластерным доступом, восстанови ClusterRoleBinding:

```bash
kubectl delete rolebinding pod-reader-binding -n sa-rbac-lab
kubectl create clusterrolebinding pod-reader-binding \
  --clusterrole=pod-reader \
  --serviceaccount=sa-rbac-lab:pod-reader
```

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

При ClusterRoleBinding ожидается: `yes` для чтения Pod во всех namespace и Pod logs; `no` для создания Deployment и чтения Secrets. При RoleBinding проверяй Pod в `sa-rbac-lab`: запрос с `-A` должен показать, что доступ не кластерный. Если impersonation запрещён, это ограничение текущей identity, а не доказательство ошибки созданного binding.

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

### Посмотри структуру JWT (это не проверка подлинности)

JWT обычно состоит из трёх Base64URL-сегментов: header, payload и signature. Для учебного разбора можно декодировать первые два сегмента локально стандартной библиотекой Python — без отправки токена в интернет:

```bash
export TOKEN
python3 - <<'PY'
import os, json, base64
parts = os.environ["TOKEN"].split(".")
if len(parts) != 3:
    raise SystemExit("Token is not a three-part JWT")
def decode(segment):
    segment += "=" * (-len(segment) % 4)
    return json.loads(base64.urlsafe_b64decode(segment))
print("HEADER:")
print(json.dumps(decode(parts[0]), indent=2))
print("PAYLOAD:")
print(json.dumps(decode(parts[1]), indent=2))
PY
```

Что искать в payload:

| Claim | Значение |
|---|---|
| `iss` | Issuer — кто выпустил токен; значение зависит от конфигурации кластера |
| `sub` | Subject — identity ServiceAccount, обычно `system:serviceaccount:<namespace>:<name>` |
| `aud` | Audience — для какого получателя предназначен токен; у API-токена должна совпадать с ожидаемой API Server audience |
| `exp` | Время истечения срока действия, Unix time |
| `iat` | Время выпуска токена, Unix time |
| `nbf` | Токен не должен приниматься до этого времени, если claim присутствует |
| `jti` | Идентификатор токена, если присутствует |
| `kubernetes.io` | Kubernetes-specific claims; могут содержать namespace, ServiceAccount UID и сведения о bound Pod/объекте |

**Важно:** декодирование лишь показывает содержимое. Оно не проверяет подпись, срок действия, audience или существование привязанного объекта. Подпись проверяет API Server при аутентификации. JWT payload не зашифрован и может содержать идентификаторы — относись к нему как к чувствительным данным.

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

## 8. Как ServiceAccount token попадает внутрь Pod

В современных Kubernetes (v1.22+) Pod обычно получает краткоживущий, автоматически ротируемый projected token. Контроллер/адмиссионный механизм добавляет projected volume, kubelet получает токен через TokenRequest API и обновляет его до истечения срока действия. Приложение должно перечитывать файл токена, а не один раз навсегда сохранять его в памяти.

Путь по умолчанию внутри контейнера:

```text
/var/run/secrets/kubernetes.io/serviceaccount/token
```

Проверить назначенный ServiceAccount и настройки Pod можно так:

```bash
kubectl get pod <pod> -n <namespace> -o jsonpath='{.spec.serviceAccountName}{"\n"}'
kubectl get pod <pod> -n <namespace> -o yaml
```

В YAML ищи `spec.serviceAccountName`, `automountServiceAccountToken` и projected volume с `serviceAccountToken`. Если приложению не нужен Kubernetes API, автоматическое монтирование можно отключить на Pod или ServiceAccount через `automountServiceAccountToken: false`.

Старые долговременные Secret-токены типа `kubernetes.io/service-account-token` не следует создавать по привычке: они не имеют обычного короткого TTL и автоматической ротации. Используй TokenRequest/projected tokens.

## 9. Диагностика типовых проблем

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

## 10. Уборка учебных объектов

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
- JWT можно декодировать, но это не проверяет подпись; API Server проверяет signature, expiry, object binding и audience.
- ClusterRole описывает permissions; ClusterRoleBinding связывает их с субъектом на уровне кластера.
- RoleBinding ссылается на Role или ClusterRole, но ограничивает выдачу прав своим namespace.
- Для `pods/log` обычно достаточно `get`; не выдавай лишние verbs на subresources.
- В Pod обычно используется автоматически ротируемый projected token; приложение должно перечитывать его после ротации.
- 401 обычно указывает на проблему authentication; 403 — на authorization, хотя точный источник отказа нужно подтвердить.
- Для production выбирай минимальные permissions и короткоживущие токены; не используй `cluster-admin` как workaround.

Официальная документация:
- [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
- [RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [kubectl create token](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_token/)
