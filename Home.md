# Welcome to the Raspi-Config wiki!

- SSH
    -[Passwordless SSH](linux/ssh-passwordless.md)
- SUDO
    - [Ubuntu](linux/ubuntu/sudo.md)
    - CentOS
    - Debian
- Bash
    - [Arrays](linux/bash/arrays.md)
    - [List Commands](linux/list_cmds.md)
    - [She Bangs](linux/shebangs.md)
----

>
#### Service File Example (systemd)
```ini
    [Unit]
    Description=ROT13 demo service
    After=network.target
    StartLimitIntervalSec=0
    [Service]
    Type=simple
    Restart=always
    RestartSec=1
    User=centos
    ExecStart=/usr/bin/env php /path/to/server.php

    [Install]
    WantedBy=multi-user.target
```
>