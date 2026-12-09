# Контрольный список по CRD

## Этап 1. Основы CRD

- Прочитать `01-what-is-crd.md`.
- Понять разницу между CRD и CR.
- Создать первый CustomResourceDefinition.
- Проверить регистрацию CRD через `kubectl get crd`.
- Проверить API через `kubectl api-resources`.
- Создать первый Custom Resource.
- Создать несколько CR одного типа.

Результат: умею самостоятельно расширять Kubernetes API собственными ресурсами.

## Этап 2. OpenAPI Schema

- Прочитать `03-crd-schema.md`.
- Изучить string, integer, number, boolean, object и array.
- Научиться использовать required и enum.
- Научиться задавать minimum, maximum, minLength и maxLength.
- Создать собственную Schema для Application.

Результат: умею описывать структуру и ограничения Custom Resources.

## Этап 3. Validation и Defaulting

- Прочитать `04-validation-and-defaulting.md`.
- Проверить работу OpenAPI Validation.
- Изучить CEL и написать собственные CEL rules.
- Настроить Defaulting.
- Понять разницу между Mutating и Validating Webhooks.
- Изучить Admission Webhooks.

Результат: умею контролировать корректность входящих Custom Resources.

## Этап 4. API Lifecycle и Versioning

- Прочитать `05-api-lifecycle.md`.
- Изучить served и storage.
- Изучить status.storedVersions.
- Создать CRD с несколькими версиями.
- Изучить Conversion Webhook.
- Понять обратную совместимость API.
- Изучить Storage Version Migration.
- Составить план безопасного обновления v1 до v2.

Результат: понимаю жизненный цикл собственного Kubernetes API.

## Этап 5. Deletion и Data Safety

- Прочитать `09-crd-deletion-and-data-safety.md`.
- Понять последствия удаления CR и CRD.
- Изучить Finalizers и проверить поведение объекта с finalizer.
- Понять разницу между удалением CRD и Controller.
- Изучить Argo CD Prune и Delete.
- Научиться диагностировать Sync Failed без необоснованного удаления ресурсов.

Результат: умею безопасно работать с Custom Resources в production-кластере.

## Этап 6. Controllers и Reconciliation

- Прочитать `06-controllers-and-reconciliation.md`.
- Понять Desired State и Actual State.
- Изучить reconciliation loop и идемпотентность.
- Изучить Watches и Events.
- Понять Spec и Status.
- Изучить OwnerReferences.
- Смоделировать работу Controller вручную.

Результат: понимаю архитектуру Kubernetes Controller.

## Этап 7. Kubernetes Operators

- Прочитать `07-operators.md`.
- Изучить архитектуру Operator.
- Разобраться с Kubebuilder и Operator SDK.
- Изучить client-go.
- Понять RBAC для Operator.
- Изучить существующий PostgreSQL Operator и разобрать его CRD и Controller.

Результат: понимаю архитектуру и назначение Kubernetes Operators.

## Этап 8. Helm и CRD

- Прочитать `08-helm-and-crd.md`.
- Изучить директорию crds/.
- Понять разницу между crds/ и templates/.
- Установить Helm Chart с CRD.
- Изучить обновление CRD и поведение CRD при helm uninstall.
- Понять риски удаления CRD.

Результат: умею учитывать жизненный цикл CRD при работе с Helm.

## Финальный проект

- Создать собственный Database CRD.
- Описать Schema и Validation.
- Добавить несколько версий API.
- Реализовать Controller на Go с помощью Kubebuilder.
- Реализовать reconciliation, добавить Status и настроить RBAC.
- Развернуть Operator в Kubernetes.
- Проверить работу через Argo CD.
- Подготовить Helm Chart.

Финальный результат: собственный Kubernetes Operator для управления Database.
