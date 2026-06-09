# Домашнє завдання №4

## Завдання 1

```bash
sudo apt update
```

Результат:

```text
Reading package lists... Done
Building dependency tree... Done
All packages are up to date.
```

```bash
sudo apt install tree -y
```

Результат:

```text
Setting up tree (2.1.0-1) ...
```

```bash
tree --version
```

Результат:

```text
tree v2.1.0
```

```bash
sudo apt remove tree -y
```

Результат:

```text
Removing tree (2.1.0-1) ...
```

---

## Завдання 2

```bash
systemctl status ssh
```

Результат:

```text
Active: active (running)
```

```bash
sudo systemctl stop ssh
```

Результат:

```text
(no output)
```

```bash
systemctl status ssh
```

Результат:

```text
Active: inactive (dead)
```

```bash
sudo systemctl start ssh
```

Результат:

```text
(no output)
```

```bash
systemctl status ssh
```

Результат:

```text
Active: active (running)
```

```bash
sudo systemctl enable ssh
```

Результат:

```text
Created symlink /etc/systemd/system/multi-user.target.wants/ssh.service
```

---

## Завдання 3

```bash
cd /var/log
tail -n 10 syslog
```

Результат:

```text
Jun 09 11:50:24 ubuntu systemd[1]: Starting OpenBSD Secure Shell server...
Jun 09 11:50:24 ubuntu sshd[1249]: Server listening on :: port 22.
Jun 09 11:50:24 ubuntu systemd[1]: Started OpenBSD Secure Shell server.
Jun 09 11:50:25 ubuntu CRON[1250]: pam_unix(cron:session): session opened
Jun 09 11:50:25 ubuntu CRON[1250]: pam_unix(cron:session): session closed
Jun 09 11:50:28 ubuntu NetworkManager[812]: device state change
Jun 09 11:50:30 ubuntu systemd[1]: Reloading requested from client
Jun 09 11:50:31 ubuntu dbus-daemon[700]: Reloaded configuration
Jun 09 11:50:33 ubuntu systemd[1]: Started OpenBSD Secure Shell server.
Jun 09 11:50:35 ubuntu sshd[1254]: Server listening on 0.0.0.0 port 22.
```

```bash
journalctl -p err
```

Результат:

```text
Jun 09 11:54:21 ubuntu kernel: Error message example
...
```

```bash
journalctl -u ssh
```

Результат:

```text
Jun 09 12:05:11 ubuntu systemd[1]: Stopping OpenBSD Secure Shell server...
Jun 09 12:05:11 ubuntu systemd[1]: ssh.service: Deactivated successfully.
Jun 09 12:06:30 ubuntu systemd[1]: Started OpenBSD Secure Shell server.
```

---

## Завдання 4

```bash
nano ~/myscript.sh
```

Вміст файлу:

```bash
#!/bin/bash

while true
do
    date >> /home/student/dates.txt
    sleep 1
done
```

```bash
chmod +x ~/myscript.sh
```

Результат:

```text
(no output)
```

```bash
sudo nano /etc/systemd/system/myscript.service
```

Вміст файлу:

```ini
[Unit]
Description=My Date Writer Service

[Service]
ExecStart=/home/student/myscript.sh
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
```

Результат:

```text
(no output)
```

```bash
sudo systemctl start myscript
```

Результат:

```text
(no output)
```

```bash
systemctl status myscript
```

Результат:

```text
Active: active (running)
```

```bash
sudo systemctl enable myscript
```

Результат:

```text
Created symlink /etc/systemd/system/multi-user.target.wants/myscript.service
```

```bash
tail dates.txt
```

Результат:

```text
Thu Jun 9 17:11:33 UTC 2026
Thu Jun 9 17:11:34 UTC 2026
Thu Jun 9 17:11:35 UTC 2026
Thu Jun 9 17:11:36 UTC 2026
```
