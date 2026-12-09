# Права доступа к volume: UID, GID, fsGroup

## Почему mount успешен, а приложение не пишет

Успешный mount означает, что volume доступен на уровне mount, но процесс приложения всё ещё может получить `Permission denied`. Linux проверяет UID/GID процесса, mode bits, ACL, права на каждый каталог пути и особенности backend (например, NFS root-squash).

Проверяй фактический runtime identity, а не только Dockerfile:

```bash
kubectl exec -n <ns> <pod> -c <container> -- id
kubectl exec -n <ns> <pod> -c <container> -- stat -c '%u:%g %a %n' /data
kubectl exec -n <ns> <pod> -c <container> -- namei -l /data/subdir
```

## runAsUser и runAsGroup

`runAsUser` и `runAsGroup` задают UID и primary GID процесса в контейнере. Если каталог на volume принадлежит другому UID/GID и не имеет подходящих group/other permissions, запись будет запрещена.

## fsGroup

`fsGroup` задаёт supplemental group для процессов Pod и может влиять на ownership/permissions volume при mount. Реальное поведение зависит от volume type и CSI driver.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: write-check
spec:
  securityContext:
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 20001
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "id; touch /data/check; sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: app-data
```

`fsGroupChangePolicy: OnRootMismatch` может сократить рекурсивную обработку больших деревьев, если поддерживается соответствующим volume path. `Always` — поведение по умолчанию в соответствующих сценариях. Для CSI driver с поддержкой `VOLUME_MOUNT_GROUP` обработку может выполнять сам драйвер, и Kubernetes не обязательно меняет ownership рекурсивно.

## Типичные ловушки

- NFS с root-squash: root из контейнера может отображаться как anonymous user на сервере.
- Read-only mount: изменение chmod/chown не сделает mount writable.
- SELinux: DAC-права могут быть корректны, но доступ блокирует SELinux policy/label.
- ACL: обычный `ls -l` не показывает всю картину; используй `getfacl`, если доступен.
- subPath: проверь владельца именно конечного каталога.
- Большой каталог: рекурсивная смена владельца может заметно замедлить старт Pod.

## Безопасный порядок исправления

1. Подтверди UID/GID процесса и владельца mount path.
2. Проверь mount flags, read-only и тип backend.
3. Сверь securityContext с требованиями образа и storage.
4. Уточни поддержку fsGroup драйвером.
5. Согласуй изменение ownership/ACL на существующих данных.
6. Проверь запись тестовым файлом и поведение после пересоздания Pod.

Не используй бездумно `chmod -R 777` или `chown -R`: это может раскрыть данные, повредить права БД и вызвать долгую нагрузку на общий storage.

Официально: [Configure a Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/), [CSI](https://kubernetes.io/docs/concepts/storage/volumes/#csi).
