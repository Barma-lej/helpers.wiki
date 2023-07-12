# Installation

## Install on NUC

Download:
* [Proxmox](https://www.proxmox.com/en/downloads)
* [rufus](https://rufus.ie/)

Create bootable USB-Stick with rufus, **choose DD as a write method**

### Partitions after installation

|     Device     |  Start  |    End    |  Sectors  |  Size  |       Type       |
|:--------------:|:-------:|:---------:|:---------:|:------:|:----------------:|
| /dev/nvme0n1p1 | 34      | 2047      | 2014      | 1007K  | BIOS boot        |
| /dev/nvme0n1p2 | 2048    | 1050623   | 1048576   | 512M   | EFI System       |
| /dev/nvme0n1p3 | 1050624 | 976773134 | 975722511 | 465.3G | Linux LVM        |
| /dev/sda1      | 2048    | 976773134 | 976771087 | 465.8G | Linux filesystem |

## Configuration

### Remove enterprise subscription

```
rm -f /etc/apt/sources.list.d/pve-enterprise.list
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" > /etc/apt/sources.list.d/pve-no-subscription.list
```

### Update and install mc

```
apt update && apt full-upgrade -y && apt install mc -y
```

### Set `* nano` as default editor

```
update-alternatives --config editor
```

### Disk operations

#### Disk partition

```
ls -l /dev | grep nvme
ls -l /dev | grep sd
```

```
fdisk /dev/sda
d
g
n
w
```
```
Welcome to fdisk (util-linux 2.33.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.


Command (m for help): d
Selected partition 1
Partition 1 has been deleted.

Command (m for help): g
Created a new GPT disklabel (GUID: AC5BFD0E-C5D5-DF47-AA89-18D4D9138065).

Command (m for help): n
Partition number (1-128, default 1):
First sector (2048-976773134, default 2048):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-976773134, default 976773134):

Created a new partition 1 of type 'Linux filesystem' and of size 465.8 GiB.
Partition #1 contains a ext4 signature.

Do you want to remove the signature? [Y]es/[N]o: y

The signature will be removed by a write command.

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

#### Add a HDD disk to proxmox

```
lsblk
```
```
|        NAME        | MAJ:MIN | RM |   SIZE | RO | TYPE | MOUNTPOINT |
|:-------------------|--------:|---:|-------:|---:|:-----|:-----------|
| sda                |     8:0 |  0 | 465.8G |  0 | disk |            |
| └─sda1             |     8:1 |  0 | 465.8G |  0 | part |            |
|   └─hdd-root       |   253:5 |  0 |   300G |  0 | lvm  | /mnt/root  |
| nvme0n1            |   259:0 |  0 | 465.8G |  0 | disk |            |
| ├─nvme0n1p1        |   259:1 |  0 |  1007K |  0 | part |            |
| ├─nvme0n1p2        |   259:2 |  0 |   512M |  0 | part | /boot/efi  |
| └─nvme0n1p3        |   259:3 |  0 | 465.3G |  0 | part |            |
|   ├─pve-swap       |   253:0 |  0 |     8G |  0 | lvm  | [SWAP]     |
|   ├─pve-root       |   253:1 |  0 |    96G |  0 | lvm  | /          |
|   ├─pve-data_tmeta |   253:2 |  0 |   3.5G |  0 | lvm  |            |
|   │ └─pve-data     |   253:4 |  0 | 338.4G |  0 | lvm  |            |
|   └─pve-data_tdata |   253:3 |  0 | 338.4G |  0 | lvm  |            |
|     └─pve-data     |   253:4 |  0 | 338.4G |  0 | lvm  |            |
```

Create physical volume
```
pvcreate /dev/sda1
```
Create Volume group **hdd**
```
vgcreate hdd /dev/sda1
```
Create logical volume with 100GB in hdd to storage Backups, ISO-Images e.t.c
```
lvcreate -L 450G -n root hdd
mkfs.ext4 -L hdd-root /dev/hdd/root
```
Create a folder inside mnt/ that will host the data of the new disk
```
mkdir -p /mnt/root
```
Edit fstab file and enter a line with the mount options
```
nano /etc/fstab
```
```
...
/dev/hdd/root /mnt/root ext4 errors=remount-ro 0 1
```
Mount logical volume
```
mount -a
```

##### Create a Directory Storage

Datacenter -> Storage -> Add
* ID - hdd-root
* Directory - /mnt/root

### [Useful сommands](https://dannyda.com/2020/05/10/how-to-delete-remove-local-lvm-from-proxmox-ve-pve-and-some-lvm-basics-commands/)

#### Unlock locked virtual machine

`rm -f /var/lock/qemu-server/lock-101.conf`

`qm unlock 100`

`qm stop 100`


Disks info
```
lsblk
```

Info
**pv** Physical Volume
**vg** Volume group
**lv** Logical Volume
```
pvdisplay /dev/nvme0n1p3
vgdisplay hdd
lvdisplay /dev/pve/root
lvdisplay /dev/hdd/root
```
```
pvs
vgs
lvs
```

Kill vm
```
ps aux | grep "/usr/bin/kvm -id VID"
kill -9 PID
```