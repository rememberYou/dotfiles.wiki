<p align="center">

![Arch Linux Icon](https://upload.wikimedia.org/wikipedia/commons/thumb/archive/a/a5/20151125181813%21Archlinux-icon-crystal-64.svg/120px-Archlinux-icon-crystal-64.svg.png)

</p>

<p align="center">Arch Linux with Btrfs and full disk encryption.</p>

---

After using Ubuntu and Debian for a while, I decided to switch to Arch Linux to provide a simple and lightweight OS. In addition, Arch Linux allows me to keep up to date with the latest versions of packages, which I greatly appreciate.

First of all, you should know that I'm willing to bring a new tutorial because I haven't yet found a tutorial to use Btrfs, encrypting the entire disk, and providing a full installation of the basic packages.

**NOTE:** don't forget that [Arch Wiki](https://wiki.archlinux.org/index.php/Installation_guide) remains the ultimate reference.

### Create a Bootable UEFI USB

On the assumption that :

-   *X* is the volume ID.
-   *Y* is the partition ID.

#### Make a FAT32 partition with boot flag  #####

    sudo fdisk /dev/sdX

#### Formatting the USB Flash Drive #####

    sudo mkfs.vfat -F32 /dev/sdXY

#### Labeling the USB Flash Drive  #####

    sudo mlabel -i /dev/sdXY ::LABEL

#### Installation of Arch Linux on the USB Flash Drive #####

Replace _archlinux_ by the name of your ISO image of Arch Linux:

    sudo dd bs=4M if=archlinux.iso of=/dev/sdX status=progress && sync

-   `bs` (block size): on modern equipment (less than 5 years old), 4MB is a good bet.
-   `if`: source of the ISO image of Arch Linux.
-   `of`: destination to install the ISO image of Arch Linux.
-   `status`: automatically print periodic updates in the standard output.

#### Start on USB key ####

To do that, checks the following things:

-   USB Flash Drive is first on the priority of boot.
-   Secure Boot is disabled.