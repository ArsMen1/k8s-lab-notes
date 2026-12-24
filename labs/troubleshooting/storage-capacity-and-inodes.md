# Lab: No space left — filesystem, inode или Node ephemeral storage?

## Цель

Отличить заполненный PVC от заполненной файловой системы Node и исчерпания inode. Используй тестовый volume; не заполняй диск Node.

## 1. Установи место возникновения ошибки

```bash
kubectl describe pod <pod> -n <ns>
kubectl describe pvc <claim> -n <ns>
kubectl describe node <node>
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Уточни, куда приложение пишет: PVC mount path, writable layer контейнера, emptyDir или filesystem Node.

## 2. Проверки внутри контейнера

```bash
df -hT /data
df -i /data
du -sh /data/* 2>/dev/null
find /data -xdev -type f | wc -l
```

- `df -h` заполнен — исчерпаны blocks/capacity.
- `df -i` заполнен — закончились inode, даже если свободные гигабайты ещё есть.
- `du` помогает найти крупные каталоги, но может не показать удалённые открытые файлы.
- Если нужна детализация по подкаталогам, используй GNU coreutils: `du -xhd1 /data`. В минимальных образах BusyBox набор ключей `du` может отличаться.

## 3. Отдели PVC от ephemeral storage

Node DiskPressure может быть вызван nodefs/imagefs, логами, writable layers или emptyDir. Это не то же самое, что заполненный внешний PVC. Сопоставь Pod ephemeral-storage requests/limits, Events и Node conditions.

## 4. Исправление и проверка

Найди источник роста, согласуй retention/log rotation/cleanup или увеличение volume. Не удаляй файлы БД вручную. После изменения проверь df -h, df -i, Node conditions и отсутствие повторных ошибок.

## Вопросы

1. Почему свободное место в df -h не гарантирует возможность создать файл?
2. Может ли внешний PVC быть свободен при Node DiskPressure?
3. Почему du иногда показывает меньше занятого места, чем df?
4. Какие данные нужны для решения об увеличении PVC?

Теория: [filesystem/Linux](../../Theory/05-storage/filesystem-linux.md), [storage troubleshooting](../../Theory/05-storage/troubleshooting.md).
