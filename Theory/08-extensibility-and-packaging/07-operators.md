# 07. Kubernetes Operators

## 1. Что такое Operator?

Operator — программный компонент, который использует Kubernetes API для автоматизации управления приложением или инфраструктурой.

Обычно Operator состоит из:

- одного или нескольких CRD;
- Custom Resources;
- одного или нескольких Controllers;
- предметной логики управления приложением.

Operator использует декларативную модель Kubernetes: пользователь описывает желаемое состояние, а Operator пытается его обеспечить через reconciliation loop.

Важно: Operator — не отдельный встроенный тип Kubernetes-ресурса. Это приложение/контроллер, работающий с Kubernetes API.

## 2. CRD vs Controller vs Operator

Это не одно и то же.

### CRD

Определяет новый тип ресурса в Kubernetes API. Сам по себе CRD не реализует бизнес-логику управления приложением.

### Controller

Наблюдает за ресурсами и выполняет reconciliation: сравнивает желаемое состояние с фактическим и предпринимает действия для устранения расхождений.

### Operator

Применяет Controller-подход для автоматизации жизненного цикла конкретного приложения или системы. Обычно сочетает CRD, Custom Resources и специализированный Controller.

Например, PostgreSQL Operator может:

- создавать PostgreSQL-кластеры;
- управлять репликацией и failover;
- создавать PVC и подключать storage;
- выполнять backup/restore;
- управлять обновлениями;
- отслеживать состояние баз данных.

## 3. Архитектура Operator

Общая схема — оператор создаёт те Kubernetes-ресурсы, которые нужны конкретному приложению. Это могут быть StatefulSet, Deployment, Pods, PVC, Services, Secrets, ConfigMaps и другие объекты.

```text
User
 |
 | kubectl apply
 v
Custom Resource
 |
 v
Kubernetes API Server
 |
 v
Operator Controller
 |
 +---- Workload resources (Deployment / StatefulSet / Pods)
 |
 +---- PersistentVolumeClaims
 |
 +---- Services / Secrets / ConfigMaps
 |
 v
Managed Application
 |
 v
Status Update
```

Не каждый Operator использует StatefulSet. Архитектура зависит от предметной области и реализации контроллера.

## 4. Пример Custom Resource

Пользователь создаёт собственный API-объект:

```yaml
apiVersion: lab.example.com/v1
kind: Database
metadata:
  name: payments-db
spec:
  engine: postgres
  version: "17"
  replicas: 3
```

Operator читает объект и создаёт необходимые Kubernetes-ресурсы. Пользователь управляет базой через API типа `Database`, а не вручную редактирует каждый зависимый объект.

## 5. Реальный пример: CloudNativePG

[CloudNativePG](https://cloudnative-pg.io/) — Operator для управления PostgreSQL в Kubernetes.

Он добавляет CRD с типом `Cluster`. Пользователь описывает экземпляр PostgreSQL, например:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: payments-db
spec:
  instances: 1
  storage:
    size: 10Gi
```

После применения CR оператор создаёт и поддерживает PostgreSQL Pod, PVC, Services и связанные ресурсы.

**Важная особенность CloudNativePG:** он не использует StatefulSet для управления постоянным хранилищем. Вместо этого оператор управляет PVC напрямую и использует собственный Pod controller. Поэтому в его namespace можно увидеть Pod и PVC, но не обязательно StatefulSet.

Это хороший пример того, что Operator не обязан строить workload через один и тот же набор встроенных контроллеров. Сравни:
- StatefulSet: PVC создаются через `volumeClaimTemplates`, по одному на ordinal;
- CloudNativePG: оператор сам управляет PVC и Pod через собственную логику.

В CloudNativePG поле `spec.storage.size` задаёт размер PVC, а `spec.storage.storageClass` позволяет выбрать StorageClass. При отсутствии явного StorageClass используется default StorageClass кластера.

## 6. Как создают Operators?

Существует несколько инструментов.

### Kubebuilder

Framework для разработки Kubernetes API и Controllers на Go. Позволяет создавать проекты, определять API, генерировать CRD и реализовывать reconciliation.

### Operator SDK

Инструментарий для разработки, тестирования и упаковки Operators. Поддерживает различные подходы к разработке операторов.

### client-go

Низкоуровневая Go-библиотека для взаимодействия с Kubernetes API. Позволяет самостоятельно создавать Controllers.

## 7. Как выглядит reconciliation?

Упрощённая логика на Go:

```go
func (r *DatabaseReconciler) Reconcile(
    ctx context.Context,
    req ctrl.Request,
) (ctrl.Result, error) {

    // 1. Получаем Database
    // 2. Читаем Spec
    // 3. Проверяем фактическое состояние зависимых ресурсов
    // 4. Создаём или обновляем нужные ресурсы
    // 5. Обновляем Status

    return ctrl.Result{}, nil
}
```

Это только схема. Реальный Controller также должен обрабатывать ошибки, удаления, конфликтующие обновления, статусы и повторные попытки.

## 8. RBAC

Operator работает через Kubernetes API. Поэтому ему необходимы соответствующие права.

Например:
- get;
- list;
- watch;
- create;
- update;
- patch;
- delete.

Права задаются через Kubernetes RBAC. Не следует выдавать Operator права cluster-admin без необходимости.

## 9. Практика

Выполни [лабораторию PostgreSQL через CloudNativePG Operator](../../labs/storage/cloudnativepg-operator.md).

В ней нужно:
1. Установить Operator и изучить его Deployment.
2. Найти CRD `clusters.postgresql.cnpg.io`.
3. Создать Custom Resource `Cluster`.
4. Проследить, какие Pod, PVC, PV и Services создал оператор.
5. Убедиться, что StatefulSet не используется.
6. Удалить Pod и проверить, что данные в PostgreSQL сохранились на PVC.

Другие известные проекты для самостоятельного изучения:
- Prometheus Operator;
- cert-manager;
- CloudNativePG.

## 10. Вопросы

1. Чем Operator отличается от CRD?
2. Может ли Operator использовать несколько CRD?
3. Зачем Operator нужен Controller?
4. Какую роль выполняет RBAC?
5. Почему Operator должен быть идемпотентным?
6. Что происходит, если Controller временно недоступен?
7. Обязан ли Operator создавать StatefulSet?
8. Как CloudNativePG связывает Custom Resource с PVC?

## 11. Практический результат

Ты должен понимать архитектуру Kubernetes Operator и уметь проследить путь от Custom Resource до управляемого приложения, включая способ, которым оператор создаёт и сохраняет данные.

Официальная документация: [CloudNativePG](https://cloudnative-pg.io/documentation/), [Storage](https://cloudnative-pg.io/docs/1.31/storage/).


Дополнительно: [Custom Pod Controller](https://cloudnative-pg.io/docs/1.31/controller/).
