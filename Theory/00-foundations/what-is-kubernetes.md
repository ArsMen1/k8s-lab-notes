# Что такое Kubernetes

Kubernetes (K8s) — платформа для управления контейнеризированными приложениями. Пользователь описывает желаемое состояние, а control plane и controllers постоянно пытаются привести фактическое состояние к нему.

Ключевая идея: Kubernetes — не просто «запускатель контейнеров», а распределённая система управления ресурсами через API.

## Основные части

- **Control plane** принимает запросы к API, хранит состояние и принимает решения о размещении и управлении объектами.
- **Worker nodes** запускают Pods и обеспечивают их сетевое и контейнерное окружение.
- **Kubernetes API** — интерфейс, через который kubectl, controllers и внешние системы читают и изменяют объекты.

## Связанные заметки

- Базовые объекты: [[glossary-core-objects]]
- Как устроен API и apiVersion: [[api-groups]]
- Как kubectl общается с API Server: [[how-kubectl-works]]
- Зачем нужны Service: [[why-service]]
- Откуда берутся образы: [container images и ImagePull](../01-workloads/container-images-and-image-pull.md)
- Порядок применения манифестов: [[order-of-manifests]]
- Как диагностировать проблемы: [[kubectl-debug]]
- Метки и селекторы: [[labels-and-selectors]]
- Аннотации: [[annotations-explained]]
- Расширение Kubernetes API через CRD: [[01-what-is-crd]]
- Развёртывание собственного кластера: [[kubeadm-bootstrap]]
