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
    After=network.target  # Optional: specify dependencies, e.g., network
    StartLimitIntervalSec=0
    [Service]
    Type=simple
    Restart=always # How the service should restart on failure
    RestartSec=1
    User=your_username # Optional: run as a specific user
    Group=your_groupname # Optional: run as a specific group
    ExecStart=/path/to/your/executable_or_script # Command to execute
    Environment=VAR_NAME=var_value # Optional: set environment variables

    [Install]
    WantedBy=multi-user.target # Specifies when the service should be started (e.g., at boot)
```
>