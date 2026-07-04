---
date: 2026-06-25
title: "(Not) Building nix configuration on arch linux"
tags: ["nixos", "arch-linux", "nix"]
---

This post shows you how I am (not) building my nix configurations on my arch linux host.

## Installation

Install nix package with `pacman -Syu nix`.

Then start nix-daemon: `systemctl start nix-daemon`.

## flake update

Navigate to your nixos configuration when running the next commands.

```shell
nix --extra-experimental-features nix-command --extra-experimental-features flakes flake update --commit-lock-file
```

## Build configuration

List available nixosConfigurations:

```shell
nix --extra-experimental-features nix-command --extra-experimental-features flakes flake show
```

Build

```shell
nix --extra-experimental-features nix-command --extra-experimental-features flakes build .#nixosConfigurations.nixos-system.config.system.build.toplevel
```

This will create a result symlink to your /nix/store/... of the build.

With `nix copy` it can be copied over ssh to another machine.
Then you can activate it on that machine.
I did not try that as I abandoned the idea to build on my arch linux host.

## Conclusion

When writing and trying this I came to the conclusion to just keep my old setup and not do the above workflow.

My old workflow is to git push my nix configuration to each vm and then rebuild switch on the vm. I automated this with a script, see [NixOS VMs update script](../2026-06-26-nixos-update-script/).

It's more secure because no nix flake input code ever runs on my arch linux host.

I also don't have to install nix at all on the host.

## See also

- https://michael.stapelberg.ch/posts/2025-06-01-nixos-installation-declarative/#enabling-flakes
- https://michael.stapelberg.ch/posts/2025-07-27-dev-shells-with-nix-4-quick-examples/#setup
- [Master Remote NixOS Deployments with deploy-rs from Windows, MacOS & Linux](https://www.youtube.com/watch?v=Tbc1KB0wIWg)
