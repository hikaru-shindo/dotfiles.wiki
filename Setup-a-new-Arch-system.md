[[_TOC_]]

## Goal

Setup a new Arch based machine under the following requirements:

- UEFI based system
- grub bootloader
- boot partition in ext4
- encrypted lvm
- lv-based swap
- lv-based root filesystem using btrfs
- subvolumes for the following directories
  - / (@)
  - /home (@home)
  - /var/logs (@logs)
  - /var/cache (@cache)
- systemd based btrfs maintenance
- restic based backups

**Out of scope for now**: Secure Boot

## Setup

### Preparations

Make sure you have a bootable and current Arch linux installation media at hand and Secure Boot is disabled on your system.  
You might want to use a tool like [Ventoy](https://www.ventoy.net/en/index.html) to create your boot media.

### Partition disks

First identify your target device using a tool like `lsblk`. For this example we assume the device `/dev/nvme0n1` as the target disk.

Start fdisk for partitioning:
```bash
fdisk /dev/nvme0n1
```

Now run the following commands to create the required partitions, replace SWAP by the desired swap space:
```
g
n
1
[Press Enter]
+512M
t
1
1 (EFI System)
n
2
[Press Enter]
+4G
t
2
4 (BIOS boot)
n
3
[Press Enter]
[Press Enter]
t
3
44 (Linux LVM)
p (prints the layout)
w (writes the layout)
q (quits)
```

The output of `p` should look something like this:

```
Disk /dev/nvme0n1: 1.82 TiB, 2000398934016 bytes, 3907029168 sectors
Disk model: WD_BLACK SN850X 2000GB
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 34AB83FA-AB23-89AB-DE83-345ADF834ADE

Device           Start        End    Sectors  Size Type
/dev/nvme0n1p1    2048    1050623    1048576  512M EFI System
/dev/nvme0n1p2 1050624    9439231    8388608    4G BIOS boot
/dev/nvme0n1p3 9439232 3907028991 3897589760  1.8T Linux LVM
```

### Setup LUKS

Run the following commands, replace the device names if necessary:

```bash
cryptsetup luksFormat /dev/nvm0n1p3
cryptsetup open /dev/nvme0n1p3 crypt
```

Choose a strong encryption password. You will need to type it in anytime you want to boot the machine into Arch Linux.

### Setup LVM

Now we need to setup our LVM with volumes housing our swap and root partitions:

Run the following commands, replace the device names if necessary:

```bash
pvcreate /dev/mapper/crypt
vgcreate arch /dev/mapper/crypt
lvcreate -L SWAP_SIZE arch -n swap
lvcreate -l 100%FREE arch -n root
```

Here is a helpful table as an orientation on the amount of swap space I'd suggest in different scenarios. Be aware, that suspend to disk numbers include a security buffer for system usage that isn't strictly required.
Feel free to apply your own reasoning:

| RAM     | General Use | with Suspend-To-Disk |
| ---     | ---         | ---                  |
| 8 GiB   | 8 GiB       | 10 GiB               |
| 16 GiB  | 8-16 GiB    | 18 GiB               |
| 32 GiB  | 8-16 GiB    | 34 GiB               |
| 64 GiB  | 8-16 GiB    | 68 GiB               |
| 128 GiB | 8-16 GiB    | 132 GiB              |

### Format filesystems

We finally can format the devices for their respective use-cases:

Make sure the `btrfs-progs` package is installed:
```bash
pacman -Sy btrfs-progs
```

We will format the EFI boot partition in FAT32 as this will be supported by any UEFI system:
```bash
mkfs.fat -F32 /dev/nvme0n1p1
```

The boot partition needs to be formatted to ext4:
```bash
mkfs.ext4 /dev/nvme0n1p2
```

Now we will need to format our swap and data partitions:
```bash
mkswap /dev/mapper/arch-swap
mkfs.btrfs /dev/mapper/arch-root
```

And finally we want to create our btrfs subvolumes:
```bash
mount /dev/mapper/arch-root /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@log
btrfs subvolume create /mnt/@cache
umount /mnt
```

### Mount filesystems

In preparation for the system installation we will need to mount the created filesystems in the correct directory structure:

```bash
# Mount the root filesystem
mount -o subvol=@,rw,noatime,autodefrag,ssd,compress=zstd /dev/mapper/arch-root /mnt

# Create all the mountpoints for subsequent mounts
mkdir /mnt/efi
mkdir /mnt/boot
mkdir /mnt/home
mkdir -p /mnt/var/logs
mkdir -p /mnt/var/cache

# Mount the boot and efi partitions
mount /dev/nvme0n1p1 /mnt/efi
mount /dev/nvme0n1p2 /mnt/boot

# Mount all the other subvolumes
mount -o subvol=@home,rw,noatime,autodefrag,ssd,compress=zstd /dev/mapper/arch-root /mnt/home
mount -o subvol=@logs,rw,noatime,autodefrag,ssd,compress=zstd /dev/mapper/arch-root /mnt/var/logs
mount -o subvol=@cache,rw,noatime,autodefrag,ssd,compress=zstd /dev/mapper/arch-root /mnt/var/cache
```

### Install the system

Install the base system. You might want to add some packages to the command if you want them installed from the get-go (e.g. nano, ranger, ...).

```bash
pacstrap /mnt base linux linux-firmware btrfs-progs base-devel neovim
```

The system will now be installed. This might take a while.

### Generate fstab

To boot we need to generate the mount information in `/etc/fstab`. The Arch Linux installation media provides a handy tool to do this easily:

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

### Setup GRUB bootloader

To install our bootloader and any of the following points we first need to chroot to our newly installed system:

```bash
arch-chroot /mnt
```

Now we are able to execute commands in the context of our newly installed system.

First we need to install some additional packages:

```bash
pacman -Sy grub efibootmgr os-prober
grub-install --target=x86_64-efi \
             --efi-directory=/efi \
             --boot-directory=/boot \
             --bootloader-id=ArchLinux \
             --recheck
```

### Set locale

### Set hostname

### Sync clock

### Create users

### Setup sudo

### Setup btrfs maintenance

### Setup restic user home backup