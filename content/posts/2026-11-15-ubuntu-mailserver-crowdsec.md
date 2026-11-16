---
date: 2026-11-15
title: "CrowdSec on my Ubuntu mailserver (Postfix in Docker)"
tags: ["crowdsec", "postfix", "docker", "ubuntu"]
---

Notes on protecting my Dockerized Postfix with CrowdSec and the iptables firewall bouncer on Ubuntu 26.04, including the DOCKER-USER gotcha.

## Install CrowdSec and the firewall bouncer

Follow https://docs.crowdsec.net/u/getting_started/installation/linux/ for installing.
My server is Ubuntu 26.04.1 LTS.
I setup the repo and installed these two packages: `crowdsec` and `crowdsec-firewall-bouncer-iptables`.
A crowdsec and firewall bouncer systemd service is automatically enabled and started.

## Smoke-test remediation with a self-ban

Banning your own IP for 1 minute.
I did what [this site](https://docs.crowdsec.net/u/getting_started/health_check/#-remediation-checks) suggested:

```shell
sudo cscli decisions add --ip <your-public-ip> --duration 1m --reason "CrowdSec remediation test"
```

I ran this in my ssh session and the session no longer responded.
After 1 minute it worked again.

## Feed Postfix logs to CrowdSec

### Install the Postfix collection

Install the crowdsec hub [postfix collection](https://app.crowdsec.net/hub/author/crowdsecurity/collections/postfix).

```shell
sudo cscli collections install crowdsecurity/postfix
```

### Configure Docker log acquisition

We have to configure how crowdsec gets postfix logs.

Because my mailserver runs in a docker container, we configure crowdsec to read docker logs of that container.

Create a file `/etc/crowdsec/acquis.d/mail-docker.yaml`.

```yaml
source: docker
container_name:
  - postfix-container-name-here
labels:
  type: syslog
```

Change the container_name to whatever your container is named.
Find out with `sudo docker ps`.

### Verify logs are being parsed

Restart the crowdsec service.

```shell
sudo systemctl restart crowdsec
```

Then check if the following command shows the container.
It might show up only after new log output was created.
At first I could not see anything, but after I checked my mail it did show up.

```shell
sudo cscli metrics show acquisition
```

## Docker-published ports and the DOCKER-USER chain

The official docs say default config bouncer does not block when service is running in docker.
Seems to be true.

### Reproduce: port 22 blocked, port 25 open

Test this the following way:

Ban yourself again.

```shell
sudo cscli decisions add --ip <your-public-ip> --duration 1m --reason "CrowdSec remediation test"
```

Test if you can connect to your server.

```shell
nc -zv <your-public-ip> 22
nc -zv <your-public-ip> 25
```

Port 22 was not connecting BUT port 25 did still work.
Port 25 is bound into the mailserver container.

### Enable DOCKER-USER in the bouncer

Change the config.

```shell
export EDITOR=nvim
sudoedit /etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml
```

Make sure `DOCKER-USER` is enabled.

```yaml
iptables_chains:
  - INPUT
  - DOCKER-USER
```

Restart the bouncer and try the above banning yourself test again.
Both `nc` commands should now fail to connect.

```shell
sudo systemctl restart crowdsec-firewall-bouncer
```

## SMTP AUTH brute force protection is missing

TODO: The official `crowdsecurity/postfix` collection does not protect against SMTP AUTH brute force (password guessing). Cover here how to close that gap. See [link](https://pieterbakker.com/crowdsec-mail-server-protection/) for now.

## See also

- https://docs.crowdsec.net/u/bouncers/firewall/
- https://pieterbakker.com/crowdsec-mail-server-protection/
