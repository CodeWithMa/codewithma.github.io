---
date: 2026-06-26
title: "NixOS VMs update script"
---

My NixOS config manages 10 VMs. Updating them one by one was tedious so I wrote a zsh script that does it all.

## The script

This is the complete script.
The script runs on my arch linux host and connects with ssh to each VM.

``` shell
#!/bin/zsh

FLAKE_UPDATE_HOST="nixos-server"

PUSH_TARGETS=(
  nixos-server2
  nixos-server3
  # ...
)

REPO_DIR="${HOME}/Configs/nixos-config"
STAMP_DIR="${HOME}/.local/state/update-nixos-vms"

is_reachable() {
  local host="$1"
  ssh -q -o ConnectTimeout=1 "$host" exit
}

get_host_stamp() {
  local host="$1"
  local stamp_file="$STAMP_DIR/$host"
  if [[ -f "$stamp_file" ]]; then
    cat "$stamp_file"
  fi
}

set_host_stamp() {
  local host="$1"
  local sha="$2"
  echo "$sha" > "$STAMP_DIR/$host"
}

rebuild_host() {
  local host="$1"

  echo
  echo "========================================"
  echo "Rebuilding $host"
  echo "========================================"
  echo

  if ssh "$host" "sudo nixos-rebuild switch"; then
    return 0
  fi

  echo "switch failed on $host, falling back to boot"
  if ssh "$host" "sudo nixos-rebuild boot"; then
    return 0
  fi

  echo "rebuild failed on $host"
  return 1
}

mkdir -p "$STAMP_DIR"

# flake update host is required
echo "Checking flake update host..."
if ! is_reachable "$FLAKE_UPDATE_HOST"; then
  echo "Required host $FLAKE_UPDATE_HOST is unreachable!"
  notify-send "$FLAKE_UPDATE_HOST unreachable"
  exit 1
fi

# only keep reachable push targets
AVAILABLE_PUSH_TARGETS=()
for host in "${PUSH_TARGETS[@]}"; do
  if is_reachable "$host"; then
    AVAILABLE_PUSH_TARGETS+=("$host")
  else
    echo "Skipping unreachable push target: $host"
    notify-send "$host unreachable (push skipped)"
  fi
done

echo "Updating flake.lock on $FLAKE_UPDATE_HOST..."
ssh "$FLAKE_UPDATE_HOST" "cd /etc/nixos && nix flake update --commit-lock-file"

cd "$REPO_DIR"

echo "Pulling latest changes..."
git pull --ff-only

NEW_HEAD="$(git rev-parse HEAD)"

echo "Current HEAD: $NEW_HEAD"

for host in "${AVAILABLE_PUSH_TARGETS[@]}"; do
  stamp=$(get_host_stamp "$host")
  if [[ "$stamp" == "$NEW_HEAD" ]]; then
    echo "$host already at $NEW_HEAD, skipping push and rebuild"
    continue
  fi

  echo "Pushing to $host..."
  if ! git push "$host"; then
    echo "Push failed on $host, skipping rebuild"
    continue
  fi

  if rebuild_host "$host"; then
    set_host_stamp "$host" "$NEW_HEAD"
    echo "Stamped $host at $NEW_HEAD"
  fi
done

stamp=$(get_host_stamp "$FLAKE_UPDATE_HOST")
if [[ "$stamp" != "$NEW_HEAD" ]]; then
  if rebuild_host "$FLAKE_UPDATE_HOST"; then
    set_host_stamp "$FLAKE_UPDATE_HOST" "$NEW_HEAD"
    echo "Stamped $FLAKE_UPDATE_HOST at $NEW_HEAD"
  fi
else
  echo "$FLAKE_UPDATE_HOST already at $NEW_HEAD, skipping rebuild"
fi
```

## How it works

- Check which hosts are reachable via SSH
- Run `nix flake update --commit-lock-file` on the designated flake update host
- Pull the updated flake.lock on the local repo
- For each reachable host do
  - if new HEAD is not the same as the saved one do
    - Push the new commit to host via `git push`
    - Run `sudo nixos-rebuild switch`
    - Track which commit host is at

## Fallback to boot

If `nixos-rebuild switch` fails the script falls back to `nixos-rebuild boot`:

``` shell
rebuild_host() {
  local host="$1"

  if ssh "$host" "sudo nixos-rebuild switch"; then
    return 0
  fi

  echo "switch failed on $host, falling back to boot"
  if ssh "$host" "sudo nixos-rebuild boot"; then
    return 0
  fi

  echo "rebuild failed on $host"
  return 1
}
```

Running `sudo nixos-rebuild switch`can fail if the system needs to be rebooted.
It would fail again and again.

## Stamps to skip already updated hosts

The script stores the git commit hash each host was last built from in `~/.local/state/update-nixos-vms/`:

``` shell
get_host_stamp() {
  local host="$1"
  local stamp_file="$STAMP_DIR/$host"
  if [[ -f "$stamp_file" ]]; then
    cat "$stamp_file"
  fi
}

set_host_stamp() {
  local host="$1"
  local sha="$2"
  echo "$sha" > "$STAMP_DIR/$host"
}
```

If a host already has the current HEAD stamped it gets skipped entirely.

## Deploy user

The VMs have a dedicated `deploy` user with passwordless sudo for `nixos-rebuild`:

``` nix
users.users.deploy = {
  isNormalUser = true;
  extraGroups = [ "wheel" ];
  openssh.authorizedKeys.keys = [
    "ssh-ed25519 This is my nice ssh pub key..."
  ];
};

security.sudo.extraRules = [
  {
    users = [ "deploy" ];
    commands = [
      {
        command = "/run/current-system/sw/bin/nixos-rebuild";
        options = [ "NOPASSWD" ];
      }
    ];
  }
];
```

This way the script can rebuild any VM without needing interactive sudo passwords.
