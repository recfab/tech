# Using snapd in WSL2

`snapd` relies on [[systemd]], which isn't supported in WSL out of the box.
There is a hack to get it to work using "poor man's containers".

First, create the namespace

```sh
sudo daemonize /usr/bin/unshare --fork --pid --mount-proc /lib/systemd/systemd --system-unit=basic.target
```

Then lookup the PID of `systemd` in the main namespace and pass it to `nsenter`

```sh
exec sudo nsenter -t $(pidof systemd) -a su - $LOGNAME
```

Now, verify it worked with `snap version`, and `snap install` to your heart's content.

## References

- [Using snapd in WSL2 - Project Discussion / WSL - Ubuntu Community Hub](https://discourse.ubuntu.com/t/using-snapd-in-wsl2/12113) 
- [GitHub - DamionGans/ubuntu-wsl2-systemd-script: \[Does not work anymore!\] Script to enable systemd support on current Ubuntu WSL2 images](https://github.com/DamionGans/ubuntu-wsl2-systemd-script)
