# Домашня робота 3

## Завдання 1

### 1.1

```bash
ps aux
```

Результат:

```text
 PID    PPID    PGID     WINPID   TTY         UID    STIME COMMAND
 398     397     398      17772  pty0      197609 20:12:07 /usr/bin/bash
 419     398     419      23900  pty0      197609 20:12:42 /usr/bin/ps
 397       1     397      22796  ?         197609 20:12:07 /usr/bin/mintty

```

### 1.2

```bash
top
```

Результат:

```text
PID USER    PR NI VIRT   RES SHR S %CPU %MEM TIME+ COMMAND
1876 mysql  20  0 1814M 420M ... S  2.0 10.5 1:34 mysqld
```

### 1.3

```bash
echo $$
```

Результат:

```text
398
```

---

## Завдання 2

### 2.1

```bash
sleep 1000 &
```

Результат:

```text
[1] 451
```

### 2.2

```bash
jobs
```

Результат:

```text
[1]+ Running    sleep 1000 &
```

### 2.3

```bash
fg %1
```

Результат:

```text
sleep 1000
```

### 2.4

```text
Ctrl + Z
```

Результат:

```text
[1]+ Stopped    sleep 1000
```

### 2.5

```bash
kill -9 451
```

Результат:

```text
[1]+ Killed     sleep 1000
```

### 2.6

```bash
nohup sleep 1000 &
```

Результат:

```text
[1] 468
nohup: ignoring input and appending output to 'nohup.out'
```

---

## Завдання 3

### 3.1

```bash
nice -n 10 sleep 1000 &
```

Результат:

```text
[2] 477

```

### 3.2

```bash
renice 15 -p 477
```

Результат:

```text
477 (process ID) old priority 10, new priority 15
```

### 3.3

```bash
ulimit -a
```

Результат:

```text
core file size              (blocks, -c) unlimited
data seg size               (kbytes, -d) unlimited
file size                   (blocks, -f) unlimited
open files                          (-n) 3200
pipe size                (512 bytes, -p) 8
stack size                  (kbytes, -s) 2032
cpu time                   (seconds, -t) unlimited
max user processes                  (-u) 256
virtual memory              (kbytes, -v) unlimited
```

---

## Завдання 4

### 4.1

```bash
df -h
```

Результат:

```text
Filesystem            Size  Used Avail Use% Mounted on
C:/Program Files/Git  178G  172G  5.9G  97% /
D:                    5.0G  4.0G  1.1G  80% /d
F:                    147G  138G  9.9G  94% /f
G:                    147G  126G   21G  86% /g
```

### 4.2

```bash
free -h
```

Результат:

```text
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       6.8Gi       924Mi       150Mi       1.1Gi       1.9Gi
Swap:           8.4Gi       7.3Gi       1.1Gi
```
