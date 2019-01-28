### How do you manage your backups?

For my daily backups, I use [BorgBackup](https://www.borgbackup.org/), which is a backup deduplication program with optional compression and authenticated encryption. This program supports all `rsync` features, with the added benefit of remote side encryption.

Avoiding as much as possible the Clouds and servers that do not belong to me, all my backups are done on my 1TB external hard drive. In order to be able to use `BorgBackup` properly, you must create a repository at the place (_e.g._, an external hard disk) where you want to make your backups. Assuming that you want to create a repository on an external hard disk whose UUID partition is `181E9F1E1E9EF44A`, then the command will be:

`borg --encryption=keyfile-blake2 /run/media/$USER/181E9F1E1E9EF44A/borg`

**NOTE:** `BLAKE2b` is faster than `SHA256` on Intel/AMD 64-bit CPUs (except AMD Ryzen and future CPUs with SHA extensions).

When the command is executed, you will be asked to enter the passphrase to unlock the `AES-CTR-256` encryption key (by default, stored in the same location as the repository), which will be used to encrypt and decrypt your data. As we used `keyfile-blake2`, the `AES-CTR-256` encryption key will be stored in `~/.config/borg/keys`.

**TIP:** I recommend you to generate a strong password, with [password-store](https://www.passwordstore.org/).

Thus, all my backups are done every week, through an [Bash script](https://github.com/rememberYou/dotfiles/blob/master/bin/.local/bin/borg) and for easier detection of the external hard disk (optional, if you are using a remote server) from this script, I created a `/dev/backup-disk` block device symlink. To do this, I had to create a `/etc/udev/rules.d/40-backup-rules` file that contains this `udev` rule:

`KERNEL=="sda", SUBSYSTEM=="block", SUBSYSTEMS=="usb", ATTRS{idVendor}=="174c", ATTRS{idProduct}=="55aa", SYMLINK+="backup-disk"`

**NOTE:** this `udev` rule must be modified according to your device. To do so, consult this [guide](http://www.reactivated.net/writing_udev_rules.html). 