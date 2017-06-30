#### An LXC as a desktop

FIXME: WIP

Note that the following syntax works only for `/dev` mounts (for example `/run` is later mounted as a tmpfs and as such everything previously mounted in it will be hidden), but looks kinda clunky:
```
lxc.hook.autodev = sh -c 'mkdir -p "$LXC_ROOTFS_MOUNT"/dev/dri && mount --bind /dev/dri "$LXC_ROOTFS_MOUNT"/dev/dri'
```
For the moment I prefer to bind mount everything two times...

For Wayland/Weston to work, they must at least access to the input & video devices and a virtual terminal.
Weston must also know which device is an input and it does so by looking at `/run/udev/data`.
The difference may be seen between the host and the LXC by running `udevadm info /dev/input/eventX`.
The host, having `/run/udev/data`, will clearly show more information than the LXC, being deprived of udev's information. Therefore, `/run/udev` must also be bind mounted.

A simple LXC configuration should include:
```
lxc.cgroup.devices.allow = c 4:7 rwm
lxc.hook.autodev = sh -c 'mknod "$LXC_ROOTFS_MOUNT"/dev/tty7 c 4 7'

lxc.cgroup.devices.allow = c 13:* rwm
lxc.mount.entry = /dev/input mnt/dev/input none bind,create=dir

lxc.cgroup.devices.allow = c 116:* rwm
lxc.mount.entry = /dev/snd mnt/dev/snd none bind,create=dir

lxc.cgroup.devices.allow = c 226:* rwm
lxc.mount.entry = /dev/dri mnt/dev/dri none bind,create=dir

lxc.mount.entry = /run/udev mnt/run/udev none bind,create=dir
```

To complete the setup, execute the following commands in the LXC and restart it:
```shell
systemctl enable getty@tty7
cat > /etc/fstab << EOF
/mnt/dev/input /dev/input none bind,create=dir
/mnt/dev/snd /dev/snd none bind,create=dir
/mnt/dev/dri /dev/dri none bind,create=dir
/mnt/run/udev /run/udev none bind,create=dir
EOF
```

The seventh virtual terminal should now be available from the host, showing the LXC's console.
Login and start Weston:
```shell
mkdir /tmp/xdg_tmp
XDG_RUNTIME_DIR=$_ weston-launch
```

The same process may be used for Xorg (depending on the hardware, access to `/dev/mem` may be required...).

For now Firefox doesn't officially support native Wayland but a [Flatpak repository exists](https://firefox-flatpak.mojefedora.cz/). Note that PulseAudio is now required by Firefox.
```shell
pulseaudio --start
```
