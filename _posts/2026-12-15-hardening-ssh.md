---
title: "Natas Level 0-10 walkthrough"
severity: info
categories: [ctf]
tags: [web security, burp suite]
---
This write-up will be dedicated to providing readers a step-by-step breakdown for solving levels 0-10 of the Natas wargame hosted at overthewire.org. The write-up will be structured like so: if you're on section "Level <#>", you're reading the steps for getting the flag required to access level <#+1> of Natas.

## Level 0

In `/etc/ssh/sshd_config`:

```
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
```

Confirm your key login works first, check the syntax with `sudo sshd -t`, then restart SSH.
