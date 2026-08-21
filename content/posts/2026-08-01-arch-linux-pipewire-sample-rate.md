---
date: 2026-08-01
title: "arch linux pipewire sample rate"
tags: ["arch-linux", "pipewire"]
---

The default arch linux configuration of pipewire has only 48khz configured.

## Check your hardware

Run this command to see which rates your hardware supports:

``` shell
grep -E 'Codec|Audio Output|rates' /proc/asound/card*/codec#*
```

## Configure your supported rates

Edit `~/.config/pipewire/pipewire.conf.d/sample-rate.conf` and add:

``` config
context.properties = {
    default.clock.allowed-rates = [ 44100 48000 88200 96000 176400 192000 352800 384000 ]
}
```

## Test it

Restart pipewire with `systemctl --user restart pipewire.service` after changing `~/.config/pipewire/pipewire.conf.d/sample-rate.conf`!

### Option 1

Run `pactl list sinks` to see what rate the output is using.

### Option 2

Run `cat /proc/asound/card0/pcm0p/sub0/hw_params` to see current sample rate.
To check if thats the correct path, cat should output 'closed' when not playing anything.

Example outputs playing files with different sample rates:

```
access: MMAP_INTERLEAVED
format: S32_LE
subformat: STD
channels: 2
rate: 44100 (44100/1)
period_size: 1024
buffer_size: 32768
```

```
access: MMAP_INTERLEAVED
format: S32_LE
subformat: STD
channels: 2
rate: 48000 (48000/1)
period_size: 1024
buffer_size: 32768
```

```
access: MMAP_INTERLEAVED
format: S32_LE
subformat: STD
channels: 2
rate: 96000 (96000/1)
period_size: 2048
buffer_size: 32768
```

## See also

- https://wiki.archlinux.org/title/PipeWire#Changing_the_allowed_sample_rate(s)
- https://bbs.archlinux.org/viewtopic.php?id=290859
