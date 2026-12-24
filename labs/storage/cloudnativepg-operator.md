# Lab: PostgreSQL через CloudNativePG Operator

## Цель

Пройти полный путь от Custom Resource до работающего PostgreSQL и увидеть, как Operator управляет не только Pod, но и постоянным хранилищем.

В лаборатории ты:

1. устанавливаешь CloudNativePG Operator;
2. создаёшь CR типа `Cluster`;
3. наблюдаешь за созданными Pod, PVC, PV и Service;
4. проверяешь, что CloudNativePG управляет PVC **напрямую**, а не через StatefulSet;
5. удаляешь Pod и проверяешь сохранность данных в PostgreSQL.

Это учебный стенд, не production-конфигурация.

## 0. Проверь кластер и storage

Используй только disposable одноузловой кластер:

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get storageclass
```

Для этой лаборатории нужен динамический StorageClass. В манифесте используется `local-path`.

Если его нет, установи локальный provisioner:

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.39/deploy/local-path-storage.yaml
kubectl rollout status deployment/local-path-provisioner -n local-path-storage --timeout=120s
kubectl get storageclass local-path
```

Если в кластере уже есть другой подходящий StorageClass, замени `spec.storage.storageClass` в `Manifests/operators/cloudnativepg/cluster.yaml` на его имя.

Local Path Provisioner хранит данные на диске Node. Он не обеспечивает HA и не заменяет backup. В его StorageClass reclaim policy `Delete`, поэтому удаление PVC может удалить данные.

## 1. Установи Operator

В примере используется CloudNativePG 1.31.0. Эта ветка поддерживает Kubernetes 1.35–1.37; перед использованием на другой версии проверь [матрицу совместимости](https://cloudnative-pg.io/docs/1.31/supported_releases/).

```bash
kubectl apply --server-side -f https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.31/releases/cnpg-1.31.0.yaml
kubectl rollout status deployment/cnpg-controller-manager -n cnpg-system --timeout=180s
kubectl get pods -n cnpg-system
```

Operator устанавливается отдельно от экземпляра PostgreSQL. Его Deployment работает в namespace `cnpg-system` и наблюдает за Custom Resources.

Проверь CRD:

```bash
kubectl get crd clusters.postgresql.cnpg.io
kubectl api-resources --api-group=postgresql.cnpg.io
```

## 2. Создай Custom Resource

Манифест [cluster.yaml](../../Manifests/operators/cloudnativepg/cluster.yaml) описывает один экземпляр PostgreSQL и запрос на PVC размером 1 GiB.

```bash
kubectl apply -f Manifests/operators/cloudnativepg/namespace.yaml
kubectl apply -f Manifests/operators/cloudnativepg/cluster.yaml
```

Посмотри, как меняется статус:

```bash
kubectl get cluster -n lab-cnpg -w
```

В другом терминале:

```bash
kubectl get pods,pvc,svc -n lab-cnpg -w
```

Дождись состояния `Cluster` Ready и готовности Pod:

```bash
kubectl get cluster,pods,pvc,svc -n lab-cnpg
kubectl describe cluster lab-postgres -n lab-cnpg
```

## 3. Проследи, что создал Operator

```bash
kubectl get cluster lab-postgres -n lab-cnpg -o yaml
kubectl get pods -n lab-cnpg -l cnpg.io/cluster=lab-postgres -o wide
kubectl get pvc -n lab-cnpg -l cnpg.io/cluster=lab-postgres -o wide
kubectl get pv
kubectl get svc -n lab-cnpg
kubectl get events -n lab-cnpg --sort-by=.metadata.creationTimestamp
```

Теперь проверь StatefulSet:

```bash
kubectl get statefulsets -n lab-cnpg
```

**Ожидаемый результат:** StatefulSet отсутствует. Это важная особенность CloudNativePG: оператор использует собственный Pod controller и управляет PersistentVolumeClaims напрямую. Не все операторы обязаны создавать StatefulSet.

Упрощённая цепочка:

```text
Cluster (Custom Resource)
        |
        v
CloudNativePG Operator
        |
        +---- PostgreSQL Pod
        |
        +---- PVC ---- PV ---- Storage backend
        |
        +---- Services / Secrets / ConfigMaps
        |
        v
Cluster status
```

Сравни это с обычным StatefulSet и его `volumeClaimTemplates`: [StatefulSet theory](../../Theory/01-workloads/statefulset.md).

## 4. Проверь, что данные переживают пересоздание Pod

Создай таблицу и запиши маркер:

```bash
kubectl exec -n lab-cnpg lab-postgres-1 -- psql -U postgres -d postgres -c "CREATE TABLE IF NOT EXISTS lab_marker (id integer PRIMARY KEY, note text); INSERT INTO lab_marker VALUES (1, 'data-survives-pod-recreation') ON CONFLICT (id) DO UPDATE SET note = EXCLUDED.note;"
kubectl exec -n lab-cnpg lab-postgres-1 -- psql -U postgres -d postgres -c "SELECT * FROM lab_marker;"
```

Удаляй Pod, но не PVC и не Custom Resource:

```bash
kubectl delete pod lab-postgres-1 -n lab-cnpg
kubectl wait --for=condition=Ready pod/lab-postgres-1 -n lab-cnpg --timeout=300s
kubectl exec -n lab-cnpg lab-postgres-1 -- psql -U postgres -d postgres -c "SELECT * FROM lab_marker;"
```

**Ожидаемый результат:** Operator восстанавливает Pod, а строка в таблице остаётся. Это демонстрирует связь между управляемым приложением и его постоянным PVC.

Один экземпляр — это не отказоустойчивая конфигурация: упражнение проверяет reconciliation и persistence, а не failover или репликацию.

## 5. Исследуй связь CR → PVC

Ответь письменно:

1. Какой CRD определяет тип `Cluster`?
2. Какой Deployment запускает Operator?
3. Какие labels связывают Pod и PVC с именем кластера?
4. Какое поле CR задаёт размер и StorageClass?
5. Какой PVC подключён к Pod?
6. Почему здесь нет StatefulSet?
7. Что будет с данными при удалении Pod? А при удалении PVC?
8. Чем отличается удаление CR от удаления Pod?

Полезные команды:

```bash
kubectl get cluster lab-postgres -n lab-cnpg -o yaml
kubectl get pod lab-postgres-1 -n lab-cnpg -o yaml
kubectl get pvc -n lab-cnpg -o yaml
kubectl get events -n lab-cnpg --sort-by=.metadata.creationTimestamp
```

## 6. Очистка

Оператор оставь установленным: он может понадобиться для следующих упражнений. Удаление CR и PVC — отдельные действия, не объединяй их без проверки:

```bash
kubectl delete cluster lab-postgres -n lab-cnpg
kubectl get pods,pvc -n lab-cnpg
```

Дождись завершения Pod и проверь, какие PVC остались. Если PVC сохранились и тестовые данные точно больше не нужны, удали каждый из показанных claims:

```bash
kubectl delete pvc <claim-name> -n lab-cnpg
kubectl delete namespace lab-cnpg
```

При `reclaimPolicy: Delete` удаление PVC через Local Path Provisioner удалит и backing directory. Не удаляй claims, если в них есть данные, которые нужно сохранить.

Не удаляй CRD и namespace `cnpg-system` в рамках этой лаборатории: удаление CRD влияет на все Custom Resources этого типа в кластере.

## Источники

- [CloudNativePG Quickstart](https://cloudnative-pg.io/docs/1.31/quickstart/)
- [Installation and upgrades](https://cloudnative-pg.io/docs/1.31/installation_upgrade/)
- [Storage](https://cloudnative-pg.io/docs/1.31/storage/)
- [Custom Pod Controller](https://cloudnative-pg.io/docs/1.31/controller/)
- [Supported releases](https://cloudnative-pg.io/docs/1.31/supported_releases/)
