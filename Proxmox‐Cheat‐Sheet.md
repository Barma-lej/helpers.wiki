# Proxmox VE — Cheat Sheet

> Команды для Proxmox VE (PVE). Выполняются на хосте через SSH или Shell в веб-интерфейсе.

---

## Table of Contents
- [Unblock VM](#unblock-vm)
- [VM Management](#vm-management)
- [Container (LXC) Management](#container-lxc-management)
- [Storage](#storage)
- [Network](#network)
- [Updates & Subscriptions](#updates--subscriptions)
- [Backup & Restore](#backup--restore)
- [Logs & Monitoring](#logs--monitoring)

---

## Unblock VM

```bash
rm -f /var/lock/qemu-server/lock-<VID>.conf
qm unlock <VID>
qm stop <VID>

# Принудительно завершить процесс ВМ
ps aux | grep "/usr/bin/kvm -id <VID>"
kill -9 <PID>
```

## VM Management

```bash
# Список всех VM
qm list

# Запустить / остановить / перезапустить VM
qm start <vmid>
qm stop <vmid>
qm reboot <vmid>
qm shutdown <vmid>

# Статус VM
qm status <vmid>

# Удалить VM
qm destroy <vmid>

# Создать снапшот
qm snapshot <vmid> <snapname>

# Откатиться к снапшоту
qm rollback <vmid> <snapname>

# Список снапшотов
qm listsnapshot <vmid>

# Войти в консоль VM
qm terminal <vmid>

# Показать конфиг VM
qm config <vmid>
```

---

## Container (LXC) Management

```bash
# Список всех контейнеров
pct list

# Запустить / остановить / перезапустить контейнер
pct start <ctid>
pct stop <ctid>
pct reboot <ctid>
pct shutdown <ctid>

# Войти в консоль контейнера
pct enter <ctid>

# Показать конфиг контейнера
pct config <ctid>

# Снапшот контейнера
pct snapshot <ctid> <snapname>
pct rollback <ctid> <snapname>
```

---

## Storage

```bash
# Список хранилищ
pvesm status

# Список содержимого хранилища
pvesm list <storage>

# Информация о диске VM
qm disk info <vmid> <disk>

# Расширить диск VM
qm resize <vmid> <disk> +10G
```

---

## Network

```bash
# Перезапустить сетевые интерфейсы
ifreload -a

# Показать сетевые интерфейсы
ip a

# Мониторинг трафика
iftop -i vmbr0
```

---

## Updates & Subscriptions

```bash
# Отключить enterprise-репозиторий (no-subscription нода)
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/pve-enterprise.list

# Добавить бесплатный репозиторий
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" \
  > /etc/apt/sources.list.d/pve-no-subscription.list

# Обновить систему
apt update && apt dist-upgrade -y

# Убрать всплывающее окно "No valid subscription"
sed -i.bak "s/data.status !== 'Active'/false/g" \
  /usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js \
  && systemctl restart pveproxy
```

---

## Backup & Restore

```bash
# Создать бэкап VM
vzdump <vmid> --storage <storage> --mode snapshot --compress zstd

# Восстановить VM из бэкапа
qmrestore /var/lib/vz/dump/<backup.vma.zst> <vmid>

# Восстановить контейнер из бэкапа
pct restore <ctid> /var/lib/vz/dump/<backup.tar.zst>
```

---

## Logs & Monitoring

```bash
# Логи PVE
journalctl -u pveproxy -f
journalctl -u pvedaemon -f

# Температура CPU
sensors

# Использование ресурсов нодой
pvesh get /nodes/<nodename>/status

# Статус кластера
pvecm status
pvecm nodes
```