---
title: "Natas Level 0-10 walkthrough"
severity: info
categories: [ctf]
tags: [web security, burp suite]
---
This write-up will be dedicated to providing readers a step-by-step breakdown for solving levels 0-10 of the Natas wargame hosted at overthewire.org. The write-up will be structured like so: if you're on section "Level <#>", you're reading the steps for getting the flag required to access level <#+1> of Natas.

## Level 0

There are many ways to solve this one, but I'll only go over three techniques that could we could utilize to our end. 

The first approach, and the simplest, is to right click on the page and click on "View page source." Commented out at the very bottom, you'll see the password we can use to access level 1 of Natas. You'll be taking advantage of this frequently throughout the walkthrough, as here is where you'll find the HTML, JavaScript, and PHP code powering the site's functionality as well as its bugs :)

The second approach makes use of a popular web proxy and HTTP data manipulator called Burp Suite, although you could use also similar tools (e.g., ZAP) to follow along. Assuming you've already configured your browser for proxying, 1) go to the "Target" section at the top left, 2) refresh the level's page, 3) click on the generated traffic within the "Site Map" tab, and 4) view the webserver's HTTP response, which is functionally the same thing as checking out that page's source code.

![Natas level 1 screenshot](/assets/Natas-level-0-burp.png) 

In `/etc/ssh/sshd_config`:

```
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
```

Confirm your key login works first, check the syntax with `sudo sshd -t`, then restart SSH.
