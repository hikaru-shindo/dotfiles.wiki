## Goal

Setup a new Arch based machine under the following requirements:

- UEFI based system
- grub bootloader
- plymouth activated in boot process
- boot partition in ext4
- encrypted lvm
- lv-based swap
- lv-based root filesystem using btrfs
- subvolumes for the following directories
  - / (@)
  - /home (@home)
  - /var/logs (@logs)
  - /var/cache (@cache)
- paru as an AUR helper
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

Install the base system.  
If you have an Intel CPU replace `amd-ucode` by `intel-ucode`.
If you own an AMD graphics card add `vulkan-radeon` to the list of packages.
You might want to add some packages to the command if you want them installed from the get-go (e.g. nano, ranger, ...).

```bash
pacstrap /mnt base linux linux-firmware btrfs-progs base-devel amd-ucode neovim fish
```

The system will now be installed. This might take a while.

### Generate fstab

To boot we need to generate the mount information in `/etc/fstab`. The Arch Linux installation media provides a handy tool to do this easily:

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

### Setup boot process

#### Configure and install GRUB bootloader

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

Now we need to configure GRUB to boot into our encrypted root partition:

```bash
# Find out the UUID of our encrypted LVM partition
blkid -s UUID -o value /dev/nvme0n1p3
# you can easily append the id to /etc/default/grub by using a >> /etc/default/grub to be able to move it in the editor instead of typing it

# edit grub defaults
nvim /etc/default/grub

# This following step is only required if you have encrypted your LVM partition. If you skipped the encryption
# GRUB should automatically get all information required from your /etc/fstab and configure the command line
# correctly on its own.
#
# Find the line GRUB_CMDLINE_LINUX= and change it to:
# GRUB_CMDLINE_LINUX="cryptdevice=UUID=[PASTE UUID HERE]:crypt root=/dev/mapper/arch-root rootfstype=btrfs rootflags=subvol=@"

# Generate grub configuration
grub-mkconfig -o /boot/grub/grub.cfg
```

#### Install and configure plymouth

This step is optional but it will provide a nicer UI to input your encryption key:
```bash
pacman -S plymouth
plymouth-set-default-theme spinner
```

#### Configure mkinitcpio and rebuild initramfs

You will now need to add to add some hooks the the kernel build process to enable the following features and therefore allow a successful boot:

- lvm2 (adds support for booting a system on an LVM)
- encrypt (adds support to boot from an encrypted device)
- btrfs (btrfs support on boot)
- plymouth (optional, only if you choose to use plymouth)

Open up `/etc/mkinitcpio.conf` in a text editor:
```bash
nvim /etc/mkinitcpio.conf
```

Find the line that starts with `HOOKS=(...)` and edit it so it looks like this (you might want to skip plymouth if you choose not to install it):
```
HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block plymouth encrypt btrfs lvm2 filesystems fsck)
```

Save the changes and rebuild the initramfs:
```bash
mkinitcpio -P
```

### Set locale

Edit `/etc/locale.gen` and uncomment any needed UTF-8 locales (e.g. en_GB.UTF-8, de_DE.UTF-8, ...). Make sure to include en_US.UTF-8, as some applications actually require it.

Now run:
```bash
locale-gen
```

To set your preferred locale run the following (replace by your preferred locale, needs to be uncommented in `/etc/locale.gen` and generated):

```bash
echo -n "LANG=en_GB.UTF-8" > /etc/locale.conf
```

Lastly we need to set which keymap we want to use for our vconsole in `/etc/vconsole.conf`:
```bash
# could also be KEYMAP=de-latin1 for example
echo -n "KEYMAP=us" > /etc/vconsole.conf
```

### Set hostname

Execute the following commands:
```
# Install hostname utility
pacman -S inetutils

# Configure hostname
echo -n MY_HOSTNAME > /etc/hostname
echo "# Static table lookup for hostnames.
# See hosts(5) for details.
127.0.0.1        localhost
127.0.1.1        MY_HOSTNAME.MY_DOMAIN MY_HOSTNAME
::1              localhost

fe00::0          ip6-localnet
fe00::0          ip6-mcastprefix
fe02::1          ip6-allnodes
fe02::2          ip6-allrouters
fe02::3          ip6-allhosts" > /etc/hosts

hostname MY_HOSTNAME

# verify your changes
hostname
# should output: MY_HOSTNAME
hostname --fqdn
# should output: MY_HOSTNAME.MY_DOMAIN
```

### Sync clock

Select your timezone and sync the system clock to your hardware clock:
```bash
# eg. /usr/share/zoneinfo/Europe/Berlin
ln -sf /usr/share/zoneinfo/[Region]/[City] /etc/localtime

hwclock --systohc
```

### Create users

Let's set a root password first. Just run the following command and set your root password:
```bash
passwd
```

Now we will create a new unprivileged user account we will actually use on a daily basis.
```bash
# create a user with their home directory, replace MY_USER by your username
# -s sets the shell
useradd -m -s /usr/bin/fish MY_USER

# change the new user's password
passwd MY_USER

# add the user to the wheel group for later use with sudo configuration
usermod -aG wheel MY_USER
```

### Setup sudo

Make sure sudo is actually installed:
```bash
pacman -S sudo
```

Now we will allow any member of the wheel group to use sudo to administrate the system:
```bash
echo -n "%wheel ALL=(ALL:ALL) ALL" > /etc/sudoers.d/wheel-allow-all
```

And lastly let's test if it actually works:
```bash
su MY_USER
sudo ls -al /root # should ask for MY_USER's password and then list the /root directory
exit
```

### Install AUR helper (paru)

Make sure `git` and `base-devel` are installed
```bash
pacman -S git base-devel
```

Now we can install paru:
```bash
# Go to homedir
cd ~

# Download the paru source code
git clone https://aur.archlinux.org/paru.git

# Build and install paru initially
makepkg -si

# Cleanup
cd ~
rm -rf paru
```

From now on paru will update itself via the normal upgrade command (`paru -Syu`)

### Setup btrfs maintenance

#### Scrub

We will use a templated time systemd unit for this task.

Create the file `/etc/systemd/system/btrfs-scrub@.service` with the following contents:
```
[Unit]
Description=Btrfs scrub for %I
Documentation=man:btrfs-scrub(8)
ConditionPathIsMountPoint=%I
RequiresMountsFor=%I
After=local-fs.target

[Service]
Type=oneshot
Nice=10
ExecStart=/usr/bin/btrfs scrub start -B %I
ExecStartPost=/usr/bin/btrfs scrub status %I
```

Now we need to define the timer template.  
Create the file `/etc/systemd/system/btrfs-scrub@.timer` with the following contents:
```
[Unit]
Description=Monthly Btrfs scrub for %I

[Timer]
OnCalendar=monthly
Persistent=true
RandomizedDelaySec=300

[Install]
WantedBy=timers.target
```

Now we have defined our systemd timer and service units we can use to actually activate the scrubbing tasks for our subvolumes:
```
# this activates the scrub for the filesystem and all subvolumes mounted under /
systemctl enable btrfs-scrub@-.timer
# If you have additional btrfs filesystems mounted (not subvolumes, another disk formatted with btrfs
# for example under /home/USER/Games
systemctl enable btrfs-scrub@-home-USER-Games.timer
```

#### Snapshots

TODO

### Networking and Bluetooth

TODO

### Setup restic user home backu

TODO