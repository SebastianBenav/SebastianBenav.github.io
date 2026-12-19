---
title: "Hardening SSH on a home lab server"
severity: info
categories: [homelab]
tags: [linux, hardening]
---
Three settings that shrink the attack surface of a fresh SSH server.

## Configuration

In `/etc/ssh/sshd_config`:

```
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
```

Confirm your key login works first, check the syntax with `sudo sshd -t`, then restart SSH.
