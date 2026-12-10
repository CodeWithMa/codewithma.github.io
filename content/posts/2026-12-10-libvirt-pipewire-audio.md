---
date: 2026-12-10
title: "PipeWire audio for local libvirt VMs"
tags: ["arch-linux", "libvirt", "pipewire", "nixos", "waypipe"]
---

I use Waypipe to open applications from my NixOS VMs on my Arch desktop. I used to keep virt-viewer open just to hear a video from my browser VM. My speakers are plugged into the same PC that runs QEMU, so I switched the VM's audio backend from SPICE to PipeWire. Now QEMU plays the video's audio through my desktop speakers.

## Start with the VM that already plays sound

I manage my system libvirt connection from a dedicated account. In virt-manager, my browser VM started with SPICE graphics, an `ich9` sound card and this host audio backend:

```xml
<audio id='1' type='spice'/>
```

The sound card already worked in NixOS. I kept both the card and the graphical console and changed where QEMU sends playback. There's no network audio sender to configure inside the guest.

## Find the process that needs access

With the guest running, run these checks in the **desktop user's terminal**:

```bash
ps -eo euser:32,egroup:32,comm | grep '[q]emu-system'
namei -l "$XDG_RUNTIME_DIR/pipewire-0"
pacman -Q libvirt qemu-audio-pipewire pipewire
```

On my host, the QEMU processes run as `libvirt-qemu`, even after the management user logs out. My PipeWire socket is `/run/user/1000/pipewire-0`. The socket itself is writable, but its parent directory belongs to my desktop user and has mode `0700`. Pointing libvirt at that directory alone doesn't give QEMU access.

The installed packages at this checkpoint were libvirt `1:12.10.0-2`, qemu-audio-pipewire `11.1.4-1` and pipewire `1:1.6.12-1`.

## Give QEMU a separate socket

I used `/run/vm-audio/pipewire-0`. Put the following line in a new `/etc/tmpfiles.d/vm-audio.conf` as root, substituting your desktop user for `alice` and your QEMU process group for `libvirt-qemu`. This recreates the directory at boot; the set-group-ID bit makes new entries inherit the directory's group.

```text
d /run/vm-audio 2710 alice libvirt-qemu -
```

Create it now with `sudo systemd-tmpfiles --create /etc/tmpfiles.d/vm-audio.conf`. The desktop user can create the socket; QEMU's group can traverse the directory but can't replace its contents.

In the desktop user's `~/.config/pipewire/pipewire.conf.d/90-vm-audio.conf`, configure the [native protocol sockets](https://docs.pipewire.org/page_module_protocol_native.html). This example retains the two default sockets. If the socket list is already customized, add the third entry to the existing list instead.

```ini
module.protocol-native.args = {
    sockets = [
        { name = "pipewire-0" }
        { name = "pipewire-0-manager" }
        { name = "/run/vm-audio/pipewire-0" mode = "0660" }
    ]
}
```

From the desktop session, restart PipeWire (this briefly interrupts audio) and inspect the new socket:

```bash
systemctl --user restart pipewire.service
namei -l /run/vm-audio/pipewire-0
```

With the example user and group, `namei` should show `srw-rw---- alice libvirt-qemu` for the socket. Check that the QEMU user can connect:

```bash
sudo -u libvirt-qemu timeout 5s pw-cli -r /run/vm-audio/pipewire-0 info 0
```

If `pw-cli` prints the PipeWire core info, the QEMU user can reach your desktop's PipeWire instance. Socket access can allow more than playback; PipeWire policy controls what the client can do.

## Switch the browser VM's audio backend

After the socket check passes, shut down the browser guest. As the management user, open its domain XML in virt-manager. Replace the existing `<audio id='1' type='spice'/>` element with:

```xml
<audio id='1' type='pipewire' runtimeDir='/run/vm-audio'/>
```

Keep the `ich9` sound device and SPICE graphics. Apply the edit and start the guest. To revert the guest test, shut it down, restore the original `<audio>` element and start it again. To revert the host test, remove the new PipeWire drop-in (or only the added socket if editing an existing list), restart the user PipeWire service and remove the new tmpfiles rule.

## Check playback on the host

Once the host socket setup and virt-manager edit are in place:

1. Start the browser VM, close virt-viewer and log out of the management account.
2. From the desktop session, open the guest browser through Waypipe and play a video. Listen through the host speakers and run `wpctl status` on the host while the video is playing. Check for an active playback stream.

I could hear the video. Under **Audio → Streams**, `qemu-system-x86_64` had active `output_FL` and `output_FR` ports linked to `ALC897 Analog`. There was a second QEMU entry with `input_FL` and `input_FR` in `[init]`; that was the input side of the same guest.

## Play two guests at once

I repeated the backend change for a second guest, keeping its existing audio ID and pointing it at the same `/run/vm-audio` directory. I could hear both guests through the speakers at once.

To check independent control, find the second guest's **playback stream** under **Audio → Streams** in `wpctl status`. Use its current stream ID in place of `ID`:

```bash
wpctl set-mute ID 1
wpctl set-mute ID 0
```

Muting that stream silenced just that guest. The other kept playing, and unmuting brought the first stream back. One host socket serves both VMs; each has its own playback control.
