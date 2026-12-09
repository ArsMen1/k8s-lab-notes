# Файловые системы и Linux storage diagnostics

## От backend до файла

Для блочного volume путь часто выглядит так: виртуальный/физический диск → block device на Node → partition (если используется) → filesystem → mount point → bind mount в Pod → файл приложения. CSI может скрывать часть деталей, а сетевые файловые системы могут не иметь локального block device.

Не предполагай, что каждый PVC соответствует видимому `/dev/sdX`: это зависит от драйвера и типа хранилища.

## Filesystem и block volume

- `Filesystem`: volume предоставляется как каталог с файловой системой.
- `Block`: контейнер получает raw device; приложение должно понимать блочный интерфейс.

Распространённые файловые системы:
- **ext4** — универсальная Linux filesystem, журналирование, широкая поддержка;
- **XFS** — распространена для больших объёмов и параллельного I/O; особенности resize зависят от направления операции и инструмента.

Не форматируй существующий диск «для проверки»: форматирование уничтожает данные.

## Пространство и inode

`df -h` показывает свободное место в filesystem, `df -i` — свободные inode. Можно получить `No space left on device`, когда блоки ещё есть, но inode закончились (например, миллионы мелких файлов).

```bash
df -hT
df -i
du -xhd1 /data 2>/dev/null | sort -h
find /data -xdev -type f | wc -l
findmnt
lsblk -f
mount
```

`du` может не учитывать удалённые, но всё ещё открытые процессом файлы. На Node для этого используют `lsof +L1`, если инструмент доступен и права позволяют.

## Latency и I/O

Симптом «приложение тормозит» может быть следствием медленного storage, но CPU, memory pressure, network и блокировки приложения выглядят похоже. На Linux полезны:
- `iostat -xz 1` — latency/throughput/utilization устройств (sysstat);
- `iotop` — процессы с I/O (если установлен и разрешён);
- `vmstat 1` — системная нагрузка и ожидание I/O;
- метрики CSI/backend — cloud volume latency, queue depth, IOPS throttling.

Не трактуй один показатель `%util` как универсальный процент «занятости диска» для всех типов устройств.

## Permissions

Проверяй numeric UID/GID процесса и владельца каталога:

```bash
id
stat -c '%u:%g %a %n' /data
namei -l /data/path/file
```

Для записи нужны права на каждый компонент пути. Root внутри контейнера, root на Node и root-squash на NFS — не эквивалентны. Подробнее: [permissions.md](permissions.md).

## DiskPressure — не то же самое, что PVC full

Kubelet отслеживает локальные ресурсы Node: nodefs, imagefs и ephemeral storage. Заполненный PVC на внешнем backend не обязательно означает Node DiskPressure. И наоборот, логи, writable layers и emptyDir могут заполнить Node, хотя PVC свободен.

```bash
kubectl describe node <node>
kubectl get node <node> -o jsonpath='{.status.conditions}'
kubectl describe pod <pod> -n <ns>
```

Официально: [Ephemeral Storage](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#local-ephemeral-storage).
