![Arch Linux Icon](https://upload.wikimedia.org/wikipedia/commons/7/74/Arch_Linux_logo.svg)

<p align="center">
<a href="#bootable-uefi-usb">Create a Bootable UEFI USB</a> &mdash;
<a href="#before-installation">Before Installation</a> &mdash;
<a href="#secure-erasure">Secure Erasure</a> <br />
<a href="#disk-partitioning">Disk Partitioning</a> &mdash;
<a href="#disk-encryption">Setup the Disk Encryption</a> &mdash;
<a href="#setup-lvm">Setup the LVM</a> <br />
<a href="#formatting-fs">Formatting the File Systems</a> &mdash;
<a href="#btrfs-subvolumes">Btrfs Subvolumes</a> &mdash;
<a href="#base-system">Base System</a> <br />
<a href="#setup-boot-manager">Setup the Boot Manager</a> &mdash;
<a href="#graphical-environment">Graphical Environment</a>
</p>

## Installation with LVM on LUKS and Btrfs

After using Ubuntu and Debian for a while, I decided to switch to Arch Linux to provide a simple and lightweight OS. In addition, Arch Linux allows me to keep up to date with the latest versions of packages, which I greatly appreciate.

First of all, you should know that I'm willing to bring a new tutorial to bring my knowledge on some details. After reading about it, I found that the right compromise between safety and comfort was still LVM on LUKS.

The main reason for this choice of encryption is that I like to have a key to unlock all the volumes of the LVM, without going through one (or more) USB keys and risk losing them.

**NOTE:** don't forget that [Arch Wiki](https://wiki.archlinux.org/index.php/Installation_guide) remains the ultimate reference.

After this installation, you will have the following disk layout:
```
+----------------------------+ +-------------------------------------------------+
| EFI system partition (ESP) | |                 Logical volume                  |
|                            | |                                                 |
| /boot                      | |                       /                         |
|                            | |                                                 |
|                            | |             /dev/mapper/lvmvg-root              |
| (may be on other device)   | |-------------------------------------------------|
|                            | |                                                 |
|                            | |            LUKS2 encrypted partition            |
| /dev/nvme0n1p1             | |                 /dev/nvme0n1p2                  |
+----------------------------+ +-------------------------------------------------+
```

where only the `ESP` is not encrypted as the bootloader needs to access the `/boot` directory and thus load the initramfs/encryption modules needed to load the rest of the system.

**NOTE:** within the encrypted partition, we will use a swap file, so that we can easily size and delete it on the fly.

Finally, the `/dev/mapper/lvmvg-root` logical volume will be format in `Btrfs` and create two sub-volume:

1. `root`
2. `home`

---

### <a name="bootable-uefi-usb"></a>Create a Bootable UEFI USB

On the assumption that:

-   *X* is the volume ID;
-   *Y* is the partition ID.

#### Make a FAT32 Partition With Boot Flag #####

```sh
sudo fdisk /dev/sdX
```

#### Formatting the USB Flash Drive #####

```sh
sudo mkfs.vfat -F32 /dev/sdXY
```

#### Labeling the USB Flash Drive  #####

```sh
sudo mlabel -i /dev/sdXY ::LABEL
```

#### Installation of Arch Linux on the USB Flash Drive #####

Replace _archlinux_ by the name of your ISO image of Arch Linux:

```sh
sudo dd if=archlinux.iso of=/dev/sdX bs=4M status=progress && sync
```

-   `bs` (block size): on modern equipment (less than 5 years old), 4MB is a good bet;
-   `if`: source of the ISO image of Arch Linux;
-   `of`: destination to install the ISO image of Arch Linux;
-   `status`: automatically print periodic updates in the standard output.

**NOTE:** as the linux system caches the system buffers, `sync` ensures that all the changes have been made.

#### Start on USB Key ####

To do that, checks the following things:

-   USB Flash Drive is first on the priority of boot;
-   Secure Boot is disabled.

### <a name="before-installation"></a>Before Installation

Before proceeding with the installation of Arch Linux, it is important to:
-   check that you have saved what you need to save;
-   check if you have an Internet access;
-   booted in UEFI mode or not.

### What Needs to Be Saved

This question is specific to each one. However here is what you should save on a hard disk before each reinstallation:
1. **Your public and private GPG keys**:
```bash
gpg --export --armor > public.key
gpg --export-secret-key --armor > private.key
```

2. **Your shared GPG and SSH files**: my shared GPG files are located in the `~/.config/gnupg/shared/` folder and my SSH files are located in the ~/.local/share/ssh/keys` folder.

3. **Your data**: mostly the `Desktop`, `Documents`, `Downloads`, `Pictures` and `Videos` folders.

**NOTE:** if like me you have your dotfiles on a GitHub repository, make sure you have pushed your latest changes. The same goes for other repositories related to your other projects. Don't forget also to save your virtual machines and containers, mine are in the `~/.local/share/qemu` and ~/.local/share/dockers` folders.

4. **Other type of data**: this can be about your courses (if it is in a separate folder not hosted on GitHub/cloud), your more personal data. In my case, I have a `~/.personal` folder where I like to keep my agenda, notes, summaries, etc.


#### Internet Access

To verify that your system has Internet access, you can check it by pinging to any site (_e.g.,_ Google):

```sh
ping -c 3 google.com
```

#### Boot Mode

To find out if you started in UEFI mode (recommended), simply check that the following command returns a list of defined UEFI variables. Otherwise, it means you have started in BIOS Legacy mode:

```sh
efivar -l
```

#### System Clock

Let's enable automatic time synchronization with the remote NTP server:

```sh
timedatectl set-ntp true
```

### <a name="secure-erasure"></a>Secure Erasure

Before the disk partitioning we need to avoid cryptographic attacks or unwanted file recovery. This is done by performing a secure erasure from the disk by overwriting the entire drive with random data. 

**NOTE:** overwriting the entire drive with random data can take hours or even days, according to the size of your drive.

#### SSD Memory Cell Clearing

If like me you have an SSD, consider performing a SSD memory cell clearing to minimize flash memory cache artifacts. Otherwise, I invite you to directly go to the <a href="#wipe-empty-disk">next section</a>.

Since I use a Lenovo ThinkPad, I have a different name for the SSD:

| SSD name      | Commonly used SSD name         |
| :-----------: | :----------------------------: |
| /dev/nvme0n1  | /dev/sdx                       |

Replace `/dev/nvme0n1` with your SSD name.

To achieve a SSD memory cell clearing, `hdparms` utility only works for devices that understand the ATA protocol (cf. [Arch Wiki](https://wiki.archlinux.org/index.php/Solid_state_drive/Memory_cell_clearing)). So, if like me, you have a NVMe SSD, then you need to install `nvme-cli`:

```sh
pacman -Sy nvme-cli
```

#### Format Namespace With New Block Format

```sh
nvme format -s 1 /dev/nvme0n1
```

Replace `/dev/nvme0n1` with your SSD name.

#### <a name="wipe-empty-disk"></a>Wipe on an Empty Disk

Let's fill our disk with random data to protect ourselves in order to protect ourselves against disclosure of usage patterns.

##### Create a temporary encrypted container on the complete device to be encrypted

```sh
cryptsetup open --type plain -d /dev/urandom /dev/nvme0n1 to_be_wiped
```

Once done, check that the container exists:

```sh
lsblk
```

##### Wipe the container with zeros

```sh
dd if=/dev/zero of=/dev/mapper/to_be_wiped bs=4096 status=progress
```

**NOTE:** a use of `if=/dev/urandom` is not required as the encryption cipher is used for randomness.

##### Close the temporary container

```sh
cryptsetup close to_be_wiped
```

### <a name="disk-partitioning"></a>Disk Partitioning (UEFI)

The partitioning that follows concerns the UEFI installation. Be careful if you want to install Arch Linux in a Legacy BIOS mode.

#### Introduction

First of all, I have different names for the partitions, but don't be lost for so little:

| Partition name  | Commonly used partition name   |
| :-------------: | :----------------------------: |
| /dev/nvme0n1p1  | /dev/sdx1                      |
| /dev/nvme0n1p2  | /dev/sdx2                      | 

Our Arch Linux will have two partitions:

| Mount point | Partition name | Partition type | Bootable flag | Suggested size          |
| :---------- | :------------- | :------------- | :------------ | :---------------------- |
| /boot       | /dev/nvme0n1p1 | EFI System     | Yes           | 512 Mo                  |
| /           | /dev/nvme0n1p2 | Linux LVM      | No            | Remainder of the device |

Where `/` will be a LVM encrypted partition having a group volume containing a physical volume and `root` as a logical volume.

Finally, as mentioned in the introduction, we will format the `root` volume in `Btrfs` and create two sub-volume:

1. `/root`
2. `/home`

**NOTE:** according to Theodore Ts'o, principal developer of `ext3` and `ext4` file systems, `ext4` has improved features, it is not a major advance; it uses old technology and is a stop-gap. He adds that `Btrfs` is the best direction because "it offers improvements in scalability, reliability and ease of management".

Without going into details, `Btrfs` is stable, allows for better data compression, easily handles snapshots and RAIDs.

#### Creation of the File System

In order to know the name of your disk, it is necessary to list the partition tables for the specified devices:

```sh
fdisk -l
```

Let's select our disk to build the table:

```sh
gdisk /dev/nvme0n1
```

Then, create a new empty GTP partition table by pressing the `o` key.

#### EFI
```sh
n
Partition number (1-128, default 1):
First sector (2048-2000409230, default = 2048) or {+-}size{KMGTP}:
Last sector (2048-2000409230, default = 2000409230) or {+-}size{KMGTP}: +512M
Current type is 'Linux filesystem'
Hex code or GUID (L to show codes, Enter = 8300): ef00
Changed type of partition to 'EFI System'
```

#### /
```
n
Partition number (2-128, default 2):
First sector (1050624-2000409230, default = 1050624) or {+-}size{KMGTP}:
Last sector (1050624-2000409230, default = 2000409230) or {+-}size{KMGTP}:
Current type is 'Linux filesystem'Hex code or GUID (L to show codes, Enter = 8300): 8e00
Changed type of partition to'Linux LVM'
```

#### Print the Partition Table

Before writing the two partitions, check that they are correct by pressing the `p` key. 

You should have such a partition table:

| Number       | Start (sector)   | End (sector)    | Size           | Code | Name       |
| :----------: | --------------:  | --------------: | :------------- | :--- | :--------- |
| 1            | 2048             | 1050623         | 512.0 MiB      | EF00 | EFI System |
| 2            | 1050624          | 2000409230      | 953.4 GiB      | 8E00 | Linux LVM  |

#### Write the Partition Table

Now that the partition table is created, all you have to do is write it to the disk by pressing the `w` key.

### <a name="disk-encryption"></a>Setup the Disk Encryption

In order to enable disk encryption, we will first create a root LUKS volume, open it and then format it.

To keep it short, LUKS is a container format that will be used to encrypt containers, where our encryption key will be stored.

#### Creation of a root LUKS volume

To encrypt our `/` partition, we will use the `cryptsetup` tool:

```
cryptsetup --hash sha512 --use-random --verify-passphrase luksFormat /dev/nvme0n1p2
Are you sure? YES
Enter passphrase (twice)
```

**NOTE:** the majority of current CPU platforms being 64 bits, I recommend using `SHA-512` which allows better performance than the `SHA-256` for keys of size ≥ 256 bytes (default size for `cryptsetup`).

#### Opening the root LUKS volume as block device

The `/` partition being encrypted, we will open the LUKS container on `/dev/nvme0n1p2` disk and name it `cryptlvm`:

```
cryptsetup open /dev/nvme0n1p2 cryptlvm
Enter passphrase
```

The decrypted container is now available at `/dev/mapper/cryptlvm`.

### <a name="setup-lvm"></a>Setup the LVM

LVM is a logical volume manager for the Linux kernel. It is thanks to it that we can easily resize our partitions if necessary.

#### Create a Physical Volume on Top of the Opened Luks Container

```sh
pvcreate /dev/mapper/cryptlvm
```

#### Add the previously created Physical Volume to a Volume Group

```sh    
vgcreate lvmvg /dev/mapper/cryptlvm
```

#### Create the root Logical Volume on the Volume Group 

```sh
lvcreate -l 100%FREE lvmvg -n root
```

### <a name="formatting-fs"></a>Formatting the File Systems

As partitions are created, each of them must be formatted with an appropriate file system:

```sh
mkfs.fat -F32 /dev/nvme0n1p1
mkfs.btrfs -L btrfs /dev/mapper/lvmvg-root
```

### <a name="btrfs-subvolumes"></a>Btrfs Subvolumes

Subvolumes are part of the filesystem with its own and independent file/directory hierarchy, where each subvolumes can share file extents. 

**NOTE:** a snapshot is also a subvolume, but with a given initial content of the original subvolume.

#### Create Btrfs Subvolumes

```sh
mount /dev/mapper/lvmvg-root /mnt
btrfs subvolume create /mnt/root
btrfs subvolume create /mnt/home
umount /mnt
```

#### Mounting Btrfs Subvolumes

```sh
SSD_MOUNTS="autodefrag,compress=lzo,discard,noatime,nodev,rw,space_cache,ssd"
mount -o subvol=root,$SSD_MOUNTS /dev/mapper/lvmvg-root /mnt

mkdir -p /mnt/{boot,home}

mount -o subvol=home,$SSD_MOUNTS,nosuid /dev/mapper/lvmvg-root /mnt/home
mount -o discard,noatime,nodev,noexec,nosuid,rw /dev/nvme0n1p1 /mnt/boot
```

Small details on the options given with the `-o` flag:
- `autodefrag`: enable automatic file defragmentation for small random writes in files with a maximum file size of 64K;
- `compress=lzo`: compresses files with the lzo type which is a lossless data compression algorithm that is focused on decompression speed;
- `discard`: enable discarding of freed file blocks using TRIM operation (useful for SSD devices);
- `noatime`: allows measurable performance gains by eliminating the need for the system to write to the file system for files that are simply read;
- `nodev`: disallows creating and accessing device nodes (used in particular for special files in /dev);
- `noexec`: does not allow the execution of executable binaries in the mounted file system;
- `nosuid`: specifies that the filesystem cannot contain set userid files;
- `rw`: allows reading and writing;
- `space_cache`: control the free space cache. This greatly improves performance when reading block group free space into memory;
- `ssd`: by default, `Btrfs` will enable or disable SSD allocation heuristics depending on whether a rotational or non-rotational device is in use.

**NOTE:** some of these options are not useful to you if you don't use an SSD.

### <a name="base-system"></a>Base system

#### Update Mirrors

Before changing anything, it is good to make a backup of this file:

```sh
cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.bk
```

To update the mirrors, we are going to use 8 threads to select the 200 most recently synchronized HTTP or HTTPS mirrors, sort them by download speed, and overwrite the file `/etc/pacman.d/mirrorlist`:

```sh
pacman -S reflector
reflector --latest 200 --threads 8 --verbose --protocol http --protocol https --sort rate --save /etc/pacman.d/mirrorlist
```

#### Installation of the Packages Onto a Given Root File System

```sh
pacstrap /mnt base btrfs-progs linux linux-firmware lvm2 man-db sudo
```

Small details about the given packages to `pacstrap`:
- `base`: package groups which include basic libraries like `gcc` and `linux`;
- `btrfs-progs`: userspace utilities to manage btrfs filesystems;
- `linux`: the kernel;
- `linux-firmware`: the firmware;
- `lvm2`: utilities for Logical Volume Manager 2;
- `man-db`: utility for reading man pages;
- `sudo`: give certain users the ability to run some commands as root.

#### Configuration of the System

In this section, we will configure the system base in order to have a decent environment.

##### Generate a fstab file

```sh
genfstab -U /mnt >> /mnt/etc/fstab
```

##### Change root into the new system

```sh
arch-chroot /mnt
```

##### Create the swap file

To create the swap file, we will create a zero length file, set the `No_COW` attribute and make sure compression is disabled:

```sh
truncate -s 0 /swapfile
chattr +C /swapfile
btrfs property set /swapfile compression none
```

Despite [RedHat's recommendation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-swapspace), I recommend 4-8GB for the size of the swap file because I don't intend to use hibernation (suspend-to-disk):
 
```sh   
dd if=/dev/zero of=/swapfile bs=1M count=8192 status=progress && sync
```

Set the permissions for the file (a world-readable swap file is a huge local vulnerability):

```sh
chmod 600 /swapfile
```

Format the `/swapfile` file to swap and activate it:

```sh
mkswap /swapfile
swapon /swapfile
```

Finally, add an entry for the swap file in the fstab:

```sh
echo "/swapfile none swap defaults 0 0" >> /etc/fstab
```

##### Set the time zone

```sh
ln -sf /usr/share/zoneinfo/Europe/Brussels /etc/localtime
```

Generate `/etc/adjtime`:
 
```sh   
hwclock --systohc
```

##### Localization

Replace `en_US` by your location in the next command and execute it.

```sh
sed -i 's/#en_US.UTF-8/en_US.UTF-8/' /etc/locale.gen
```

Generate the locales:

```sh
locale-gen
```

Set the `LANG` variable in `/etc/locale.conf`:

```sh
echo "LANG=en_US.UTF-8" >> /etc/locale.conf
```
##### Network Configuration

Install and enable network management daemon:

```sh
pacman -S networkmanager
systemctl enable NetworkManager    
```

In this example, the computer hostname is ThinkPad. Replace it with whatever you like.

```sh
echo ThinkPad > /etc/hostname
```

Add matching entries to `/etc/hosts`:

```sh
echo "127.0.0.1  localhost" >> /etc/hosts
echo "::1        localhost" >> /etc/hosts
echo ":127.0.1.1 ThinkPad.localdomain  ThinkPad" >> /etc/hosts
```

##### Set the root password

```sh
passwd
```

##### Create the main user

In order to avoid using `root` all the time, it is important to create your user account with the command below, by replacing `Who Cares` with your full name and `someone` with your username:

```sh
useradd -m -G storage,video,wheel -c 'Who Cares' -s /bin/bash someone
passwd someone
```

Small details about the given groups to `someone`:
- `storage`: pre-systemd group, to give access to removable drives;
- `video`: pre-systemd group, to give access to video capture devices;
- `wheel`: administration group, commonly used to give privileges to perform administrative actions.

Finally, allow users to sometimes have `root` privileges in order to perform some administrative tasks:

```sh    
sed -i '/# %wheel ALL=(ALL) ALL/s/^# //' /etc/sudoers
```

##### Create an initial ramdisk environment

```sh
nano /etc/mkinitcpio.conf
```

When using the ramdisk environment, it is necessary to take into account LVM, `Btrfs` support and others.

1. Add `vfat` in the `MODULES` section.

2. Add `encrypt lvm2 resume` in the `HOOKS` section **before** `filesystems`.

3. Remove `fsck` from the `HOOKS` section: Thus, `systemd` will `fsck` all filesystems having a `fsck` pass number greater than 0 (either from `/etc/fstab` or a user-supplied unit file).

4. Add `btrfs` at the end of `HOOKS`.

To summarize, you must have this in your `MODULES` and `HOOKS` sections:

```sh
MODULES=(vfat)
HOOKS=(base udev autodetect modconf block encrypt lvm2 resume filesystems keyboard btrfs)
```

Finally, recreate the `initramfs` image:

```sh
mkinitcpio -p linux
```

### <a name="setup-boot-manager"></a>Setup the Boot Manager

Since we have an EFI system and we will probably not use all the features of GRUB, we will install `systemd-boot` for our simple UEFI boot manager that executes configured EFI images.

#### Install systemd-boot into the EFI system partition

```sh
bootctl install
```

#### Configuring the Loader

```sh
echo "default  arch" > /boot/loader/loader.conf
echo "timeout  0" >> /boot/loader/loader.conf
echo "console-mode max" >> /boot/loader/loader.conf
echo "editor   no" >> /boot/loader/loader.conf
```

Small details about the given parameters entered:
- `default`: default entry to select;
- `timeout`: menu timeout in second, useful to allow people who have multiple operating systems;
- `console-mode`: changes UEFI console mode;
- `editor`: whether to enable the kernel parameters editor or not. Strongly recommended to set this option to `no` to avoid bypass root password and gain root access.

#### Adding the Loader

To add the loader, it is necessary to distinguish 2 cases:
1. For AMD processors the microcode updates are available in `linux-firmware`, which is installed as part of the base system.
2. For Intel processors, it is necessary to install the `intel-ucode` package and add the line `initrd /intel ucode.img` as shown below:

```sh
pacman -S intel-ucode

echo "title   Arch Linux" > /boot/loader/entries/arch.conf
echo "linux   /vmlinuz-linux" >> /boot/loader/entries/arch.conf
echo "initrd  /intel-ucode.img" >> /boot/loader/entries/arch.conf
echo "initrd  /initramfs-linux.img" >> /boot/loader/entries/arch.conf
echo "options cryptdevice=UUID=$(blkid /dev/nvme0n1p2 -s UUID -o value):lvm:allow-discards root=/dev/mapper/lvmvg-root rootfstype=btrfs rootflags=subvol=root resume=/dev/mapper/lvmvg-root resume_offset=$(filefrag -v /swapfile | sed '4q;d' | awk '{print $4}' | cut -d'.' -f1) quiet splash rw" >> /boot/loader/entries/arch.conf
```

Where the `<UUID>` in `cryptdevice` corresponds to the `UUID` of the encrypted root (_e.g.,_ `/dev/nvme0n1p2`).

Small details about the given parameters entered:
- `title`: operating system name;
- `linux`: path to `vmlinuz` (statically linked executable file that contains the Linux kernel);
- `initrd`: path to `initramfs`;
- `options`: command line options to pass to the EFI program or kernel parameters.

Small details about the options given to the `cryptdevice`:
- `allow-discards`: enables TRIM support on the SSDs;
- `rootfstype`: root file system type;
- `resume`: allows you to resume after suspending the computer from the disk, keeping the swap space intact.

#### Reboot

Congratulations, we are ready for a first reboot, don't forget to remove installation media:

```sh
exit
umount -R /mnt
reboot
```

### <a name="graphical-environment"></a>Graphical Environment

The installation of Arch linux being done, this section can be optional for you, since your desires for the GUI are probably different from mine.

However, if you are interested in trying my graphical environment, then this section may be useful for you.

**NOTE:** This section includes the installation of the main base packages I use, and therefore does not include an exhaustive list.

#### Wayland Compositor

To do things right to the end, I invite you to adopt [sway](https://github.com/swaywm/sway), an i3-compatible Wayland compositor:

```sh 
sudo pacman -S sway
```

To allow Wayland support in Qt 5 and to run Xwayland applications (since many applications are not natively compatible with Wayland) here are the two packages to install:

```sh
yay -S qt5-wayland xorg-server-xwayland 
```

Complementary to `sway`, install third-party packages:

```sh
pacman -S gammastep grim imv jq light mako rofi-lbonn-wayland-git slurp swappy swayidle swaylock waybar wf-recorder xbindkeys
```

Small details about third-party packages:
- `gammastep`: adjusts the color temperature for Wayland;
- `grim`: region selector for a Wayland compositor;
- `imv`: image viewer for X11 and Wayland, aimed for tiling window managers;
- `jq`: command-line JSON processor;
- `light`: control backlights;
- `mako`: lightweight notification daemon for a Wayland compositor;
- `slurp`: allows you to take images for a Wayland compositor;
- `swappy`: Wayland native snapshot and editor tool
- `swayidle`: idle management daemon for a Wayland compositor;
- `swaylock`: screen locker for a Wayland compositor;
- `waybar`: highly customizable Wayland bar for Sway and Wlroots based compositors;
- `wf-recorder`: screen recorder for Wlroots based compositors;
- `rofi-lbonn-wayland-git`: program launcher for a Wayland compositor;
- `xbindkeys`: launch shell commands with your keyboard or your mouse (works also for Wayland).

#### AUR Helper
    
Unless you want to install all your packages manually, you should use an AUR helper and more specifically [yay](https://github.com/Jguer/yay):

```sh
pacman -S git
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -sri
cd .. && rm -r yay
```

#### Command-Line Copy/Paste Utilities for Wayland

To avoid problems, I recommend using the development version:

```sh
yay -S wl-clipboard-git
```

#### Terminal

As a terminal, I use [alacritty](https://github.com/jwilm/alacritty), a cross-platform, GPU-accelerated terminal emulator:

```sh
pacman -S alacritty
```

#### Shell

For the Shell, I like to use ZSH for its many features:

```sh
pacman -S zsh zsh-completions
```

Regarding configuration management and zsh plugins, [oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh) is recommended:

```sh
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
mv ~/.oh-my-zsh ~/.conf/oh-my-zsh
```

To respect XDG base dir specs, I store my ZSH history in a more appropriate place (e.g., `~/.cache/zsh/zsh_history`).

```sh
touch ~/.cache/zsh/zsh_history
```

**NOTE:** without its creation, the terminal history will never be saved.

#### Text Editor

[GNU Emacs](https://www.gnu.org/software/emacs/), of course:

```sh
yay -S emacs-git
```

**NOTE:** to avoid random issues, prefer the stable version `emacs`

If you would li ke to install [my GNU Emacs configuration](https://github.com/rememberYou/.emacs.d), nothing could be easier:

```sh
git clone https://github.com/rememberYou/.emacs.d.git ~/.emacs.d
```

#### Web Browser

I use [qutebrowser](https://github.com/qutebrowser/qutebrowser), a keyboard-driven, vim-like browser based on PyQt5:

```sh
pacman -S qutebrowser pdfjs
```

#### Network Tools

```sh
yay -S dmenu gnome-keyring networkmanager-dmenu-git nmap
```

Small details about third-party packages:
- `dmenu`: to make `networkmanager-dmenu-git` works
- `gnome-keyring`: provides limited command-line access to the Gnome keyring.
- `nmap`: utility for network discovery and security auditing.
- `networkmanager-dmenu-git`: dmenu for network manager.

#### NTFS

```sh
pacman -S ntfs-3g
```

#### Image Manipulation

For what I do, [gimp](https://www.gimp.org/) and [inkscape](https://inkscape.org/), satisfies me:

```sh   
pacman -S gimp inkscape
```

#### Install my Dotfiles Configuration

Using [GNU Stow](https://www.gnu.org/software/stow/), installing the configuration of my dotfiles is easy:

```sh
pacman -S stow
git clone https://github.com/rememberYou/dotfiles.git .dotfiles
cd .dotfiles
chmod +x stowsym.sh
./stowsym.sh -i

ln -sf ~/.config/bash/.bashrc ~
ln -sf ~/.config/zsh/zshenv ~/.zshenv
```

#### Media Player

I prefer [mpv](https://mpv.io/), because it has a video output based on OpenGL:

```sh
pacman -S mpv
```

#### Keymap

If like me you need to write French on a qwerty keyboard, then `xkb-qwerty-fr` allows you to provide a French qwerty keymap:

```sh
yay -S xkb-qwerty-fr
```

#### Printer

Firstly, install `cups`, the standards-based, open source printing system:
 
```sh   
yay -S cups
```
    
Then, enable and start the service:

```sh   
systemctl enable org.cups.cupsd.service --now
```

Following that, install the CUPS driver for your printer (_e.g.,_ Brother MFC-J4710DW):

```sh
yay -S brother-mfc-j4710dw
```

Finally, add your printer with the CUPS interface or in command line (_e.g.,_ for my printer):

```sh
lpadmin -p Brother_MFC-J4710DW -D "Brother MFC-J4710DW" -E -L "Home" -v lpd://BRW0C84DC59D665/BINARY_P1 -m brother_mfcj4710dw_printer_en.ppd 
```

#### Sound System

Let's use ALSA to manage device drivers and lowest-level support for audio hardware:

```sh
pacman -S alsa-utils
```

In order to be able to manage several simultaneous inputs, and to allow networked audio, let's install PulseAudio as a sound server:

```sh
pacman -S pulseaudio
```

To control PulseAudio volume with a GUI and a shell, `pulseaudio-ctl` and `pavucontrol-qt` are perfect:
 
```sh
yay -S pavucontrol-qt pulseaudio-ctl
```

Finally, let's install audacity in case we need to do sound processing:

```sh
pacman -S audacity
```

#### Icons

Managing icons can be a real mess. That's why I recommend installing the [Nerd Fonts](https://www.nerdfonts.com/) which have a large collection of icons:

```sh
yay -S nerd-fonts-complete
```

**NOTE:** this package will also install `adobe-source-code-pro-fonts` if like me, you are a fan of the `Adobe Source Code Pro` font.

#### Syncthing

```sh
pacman -S syncthing
```

Finally, enable and activate the service:

```sh
systemctl enable syncthing --user --now
```

Once the service is activated, the next step is to make the devices that will need to be synchronized communicate with each other. To do this, it is necessary to go to the web interface (`http://localhost:8384`) that is available after activating the service (as shown above).

For example, the synchronization of a computer and a phone is done in 3 steps:
1. install `syncthing` to your phone;
2. add the device ID of the computer to the the `syncthing` of the phone;
3. add the device ID of the phone to the computer (you can detect a proximity device to avoid copying the device ID).

There are two things I like to sync between my phone and my computer:
1. my agenda;
2. the contents of my phone.

**NOTE:** the synchronization of the contents of my phone allows me to have a backup of my phone and also to access and modify the content of my phone directly with the computer.

To synchronize the contents (_e.g.,_ `/storage/emulated/0/`) of your phone, simply create a folder (_e.g.,_ `Phone`) in the `syncthing` of the phone and check the box to synchronize it with the computer that has been added.

Once this is done, the computer's syncthing will display a notification that the phone would like to share the folder (_e.g.,_ `Phone`), then simply accept the sharing and specify the folder (_e.g.,_ `~/Phone`) where the synchronization will take place.

One last thing I like to do is synchronize local music between my phone and my computer. After the Music folder on your phone is created by Syncthing, a symbolic link is enough to do that:

```sh
ln -s ~/Phone/Music ~/Music
```

#### TeX

```sh
pacman -S biber texlive-most
```

#### Mailbox

To manage my emails with GNU Emacs and/or command line, `mu` is perfect:

```sh
yay -S mu
```

For GNU Emacs:

```sh
mkdir -p mails/personal/{erroriamnotfound,terencio-agozzino}
mu init --maildir=~/mails \
    --my-address=erroriamnotfound@gmail.com \
    --my-address=terencio.agozzino@gmail.com
mu index
```

**NOTE:** you need to use `--my-address` for every e-mail adress you use in a multiple account setup.

To synchronize Maildir and IMAP4 mailboxes, I use `isync`:

```sh
pacman -S isync
```

By default, Google blocks `isync` for email downloads. Therefore, you need to go to Google's security page and enable the "Allow less secure apps" feature.

Next, retrieve the emails for all channels:

```sh
mbsync -a
```

To automatically synchronize emails, we will create a service and a timer:
1. [mbsync.service](https://github.com/rememberYou/dotfiles/blob/master/systemd/.config/systemd/user/mbsync.service): mailbox synchronization service;
2. [mbsync.timer](https://github.com/rememberYou/dotfiles/blob/master/systemd/.config/systemd/user/mbsync.timer): timer that configures `mbsync` to run 2 minutes after startup, then every 5 minutes.

Finally, enable and activate the timer:

```sh
systemctl --user enable mbsync.timer --now
```

#### RSS/Atom Feed Reader

Even if I use GNU Emacs, I like to read my RSS/Atom feds with [newsboat](https://github.com/newsboat/newsboat), for its performance:

```sh
pacman -S newsboat
```

#### Other

Nowadays, it is essential to have an SSD. It is therefore important to control the decrease in the life span of the your SSD. To do this, I use the `hdsentinel`, but be careful that it cannot protect you from a power failure killing the SSD:

```sh
yay -S hdsentinel
```

In order to save the read and write cycles of the SSD and thus extend the lifetime of the SSD, the browser profile can be moved in RAM with `profile-sync-daemon`:

```sh
pacman -S profile-sync-daemon
```

Finally, enable and activate the service:

```sh
systemctl --user enable psd --now
```

Read PDF:

```sh
pacman -S evince
```

Locate:

```sh
pacman -S mlocate
```

Update the database:
   
```sh
sudo updatedb
```

Others:

```sh
pacman -S translate-shell youtube-dl
```

#### Pacman

Automatically enable colors for `pacman` and `yay` output on a tty:

```sh
sudp sed -i 's/#Color/Color/' /etc/pacman.conf
```

To automatically update mirrors, create a service and a timer (cf. [Arch Wiki](https://wiki.archlinux.org/index.php/Reflector))

#### Battery

In order to improve the service life of the lithium battery, we will only allow charging and discharging thresholds.

To start loading, when it is less than 75% of its maximum capacity:

```sh
sudo echo 75 > /sys/class/power_supply/BAT0/charge_start_threshold
```

To stop loading when it is at 85% of its maximum capacity:

```sh
sudo echo 85 > /sys/class/power_supply/BAT0/charge_stop_threshold
```

#### Password Manager

```sh
pacman -S gopass pass
```

#### GnuPG

```sh
ln -sf ~/dotfiles/gnupg/.gnupg/gpg.conf gpg.conf
ln -sf ~/dotfiles/gnupg/.gnupg/gpg-agent.conf gpg-agent.conf
```

#### YubiKey

```sh
pacman -S yubikey-manager acsccid
```

Finally, enable and activate the service:

```sh
systemctl enable pcscd.service --now
```

#### Virtualization

```sh
pacman -S qemu samba
```

#### Spell checker and translator

```sh
pacman -S aspell hunspell hunspell-en_US hunspell-fr
```

#### Emojis

To fix the majority of issues related to emojis (e.g., with `rofi` and `qutebrowser`), Google Noto emoji does the job.

```sh
yay -S noto-fonts-emoji
```

#### Python

```sh
pacman -S python-black pyenv python-isort pyright
```

#### Time-based job scheduler

For everyday needs, cronie does the job well:

```sh
pacman -S cronie
```

A good practice is to regularly back up the installed packages, in order to easily reinstall the list of packages during a future reinstallation of your system.

To do this, create the location where you want to make your backups and edit the current `crontab`:

```sh
mkdir -p ~/Backups/packages
crontab -e 
```

where the rules to be added to the crontab are:

```sh
5 */2 * * * /usr/bin/yay -Syuw --noconfirm
*/50 * * * * echo "$(yay -Qnq)" > ~/Backups/packages/native.list
*/50 * * * * echo "$(yay -Qmq)" > ~/Backups/packages/foreign.list
```

#### Restore Your Data

If like me you have stored your data on a hard drive, first install `ntfs-3g`:

```sh
pacman -S ntfs-3
```

Next, mount the partition of your hard drive (_e.g.,_ `/dev/sad1`):

```sh
sudo ntfs-3g /dev/sda1 /mnt
```

Your data is now available in `/mnt`, all you have to do is place it on my system in the right place! When you have finish, unmount the partition of your hard drive:

```sh
sudo umount /mnt
```

#### NTP

Useful to synchronize the time with a NTP server.

```sh
systemctl enable systemd-timesyncd.service --now
```

#### Mouse

I'm using a Razer DeathAdder V2, but pick the drivers for your mouse.

```sh
yay -S openrazer-meta
sudo gpasswd -a $USER plugdev
yay -S linux-header
yay -S polychromatic-git
```