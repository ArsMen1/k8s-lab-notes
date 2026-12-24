# CloudNativePG manifests

Манифесты для [лаборатории PostgreSQL Operator](../../../labs/storage/cloudnativepg-operator.md).

- `namespace.yaml` — namespace `lab-cnpg`.
- `cluster.yaml` — Custom Resource `Cluster`, один экземпляр PostgreSQL и PVC 1 GiB через StorageClass `local-path`.

Перед применением установи CloudNativePG Operator и проверь StorageClass. Если используешь другой provisioner, замени `spec.storage.storageClass` в `cluster.yaml`.

Не применяй манифесты в production. Не удаляй PVC и namespace, пока не проверил, что данные disposable.
