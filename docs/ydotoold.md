# ydotoold

`ydotool 1.0.4-3` installs `/usr/bin/ydotool` (client) and `/usr/bin/ydotoold`
(daemon).

## Access

Durable access comes from membership of the `input` group:
`/usr/lib/udev/rules.d/80-uinput.rules` sets `GROUP="input" MODE="0660"` on
`/dev/uinput`.

The session that first tested this bridged access with
`setfacl -m u:xaxeric:rw /dev/uinput`. That ACL is disposable: after one reboot
or re-login, group membership alone is enough.

The `uinput` kernel module was already loaded (`lsmod | grep uinput`), so
loading it first was not part of this setup. The group membership was added
with `usermod -aG input xaxeric`, and it only reaches an already-running
process at the next login.

## Service

The daemon runs in user scope:

```
systemctl --user enable --now ydotool.service
```

Socket: `/run/user/1000/.ydotool_socket`. Override the path with
`YDOTOOL_SOCKET`.

The daemon creates the socket at startup, so a client that connects before
that point fails with `failed to connect socket ...: No such file or directory`.
Start the unit first, or retry the client.

## Usage

```
export YDOTOOL_SOCKET="${XDG_RUNTIME_DIR}/.ydotool_socket"
ydotool key 28:1 28:0                  # Enter press, then release
ydotool mousemove --absolute 400 300   # absolute pointer move
ydotool mousemove 10 -5                # relative move
```

`--absolute` takes device coordinates, not pixels. On this machine an absolute
x of 960 reaches the right edge of the 1920-wide output, so a pixel target must
be halved. Measured here: y maps exactly 2× (`--absolute 512 209` landed at
`1029, 418` from `579, 580`), while x carries a few pixels of offset, so halving
is an approximation and a round trip may land one to six pixels off.
