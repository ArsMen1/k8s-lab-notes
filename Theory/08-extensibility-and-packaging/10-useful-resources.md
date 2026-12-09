# Полезные ресурсы по CRD, Controllers и Operators

Полезная документация, инструменты и проекты для изучения CustomResourceDefinitions, Controllers и Operators.

## Официальная документация Kubernetes

Изучи разделы о Custom Resources, расширении Kubernetes API через CRD, версиях CRD, storage versions, storage version migration и Admission Controllers.

## API и validation

Полезные спецификации и темы:

- OpenAPI Specification.
- CEL Language и Kubernetes CEL Validation.
- OpenAPI Schema и Structural Schemas.
- CEL Validation Rules.
- Defaulting.
- Admission Webhooks.
- Conversion Webhooks.

## Controllers и Operators

Инструменты разработки Kubernetes Controllers:

- Kubebuilder.
- Operator SDK.
- client-go.
- Controller Runtime.

## Примеры реальных Operators

Изучай реальные реализации CRD и Controllers:

- [Prometheus Operator](https://github.com/prometheus-operator/prometheus-operator) — Prometheus CRD, ServiceMonitor, PodMonitor, PrometheusRule и reconciliation.
- [CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg) — PostgreSQL Cluster CRD, управление PostgreSQL, репликация, backup/restore, Status и Conditions.
- [cert-manager](https://github.com/cert-manager/cert-manager) — Certificate, Issuer, ClusterIssuer, Admission Webhooks и Controller.
- [Argo CD](https://github.com/argoproj/argo-cd) — Application CRD, ApplicationSet CRD, Sync, Health и Resource Lifecycle.

## GitOps и Argo CD

Изучи Argo CD Documentation, Sync Options, Sync Waves и Automated Sync. Особое внимание удели:

- Pruning.
- Self Heal.
- Sync Waves.
- SkipDryRunOnMissingResource.
- Replace и Force.
- Resource Hooks.

## Helm и CRD

Изучи Helm Documentation, Helm Charts и рекомендации Helm по CRD.

## Рекомендуемый порядок изучения

1. Kubernetes Custom Resources.
2. CRD Schema and Validation.
3. API Versioning.
4. Controllers and Reconciliation.
5. Kubebuilder.
6. Operator SDK.
7. Real-world Operators.
8. Helm and GitOps.

## Практическая рекомендация

Не ограничивайся чтением документации. Открывай GitHub-репозитории реальных Operators и изучай:

- `config/crd/bases/`
- `api/`
- `controllers/`
- `config/rbac/`
- `config/manager/`
