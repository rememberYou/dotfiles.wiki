### Why don't you use GPG according to XDG specifications?

First of all, it is important to know that Arch Linux already creates a GnuPG service and activates it for us. In addition, one good thing to know is that since version 2.1 of `gpg`, it is no longer necessary to configure `GPG_AGENT_INFO`.

In the past, I had to set the `GNUPGHOME` environment variable in my [xdg](https://github.com/rememberYou/dotfiles/blob/master/sh/.config/sh/xdg) file:

`export GNUPGHOME="$XDG_CONFIG_HOME/gnupg"`

This one, allowing to indicate to GPG that the configuration file is no longer in the home, but in the locality filled by this variable.

However, this configuration has the issue that there will exist two `gpg-agent` running on your machine. The `systemd` one (default) and the one created by the user, notified by an extra folder in `/run/user/$UID/gnupg`.

This will cause some problems. Especially if you create a `systemd` service unit (_e.g._ `mbsync.service`) that needs to use `gpg-agent`:

```bash
[Unit]
Description=Mailbox synchronization service
Wants=network-online.target gpg-agent.socket
After=network.target network-online.target dbus.socket gpg-agent.socket

[Service]
Type=oneshot
ExecStart=mbsync -c /home/someone/.config/isync/mbsyncrc -Va
Environment=MU_HOME="%C/mu"
StandardOutput=syslog
StandardError=syslog
```

Indeed, even if it is informed about the `systemd` service unit to use `gpg-agent`, it will always return a GPG key decryption error.

**NOTE:** the extra directory are used when you use a non-default `gpg` home. The reason of this is that the hash has the length option of a unix socket name which is limited (~ 108 characters).

So, while waiting for the next releases of `gpg` to handle this unix socket length issue, `gnupg` is in the home (`~/.gnupg`).