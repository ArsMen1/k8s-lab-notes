# Cluster Operations

Раздел описывает повседневное управление кластером, диагностику control plane и безопасные операционные процедуры.

## Kubernetes API и инструменты

- [kubectl basics](kubectl-basics.md)
- [How kubectl works](how-kubectl-works.md)
- [kubectl debug](kubectl-debug.md)
- [kubectl cheatsheet](cheatsheet.md)
- [Порядок применения манифестов](order-of-manifests.md)

## Control plane и cluster lifecycle

- [etcd](etcd-explained.md)
- [kubeadm bootstrap](kubeadm-bootstrap.md)
- [Managed vs self-hosted](managed-vs-self-hosted.md)
- [Cluster upgrade](cluster-upgrade.md)

## Node maintenance и эксплуатация

- [PodDisruptionBudget](pod-disruption-budget.md)
- [Ansible troubleshooting](ansible-troubleshooting.md)
- [Откуда берётся NGINX](where-is-nginx-from.md)

PDB рассматривается здесь в контексте drain и voluntary disruptions; его влияние на доступность приложений также связано с reliability.
