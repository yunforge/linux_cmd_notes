`w`：显示**当前登录用户，以及他们正在做什么**。

```bash
$ w
 17:10:00 up 0:20,  2 users,  load average: 0.10, 0.20, 0.15
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
alice    pts/0    192.168.1.10     17:00    0.00s  0.05s  0.01s w
bob      tty1                      16:30    5:00   0.10s  0.05s -bash

```

- 第一行：和 `uptime` 内容一样
- 第二行：
  - `USER`：用户名
  - `TTY`：终端
  - `FROM`：登录来源 IP 或主机名
  - `LOGIN@`：登录时间
  - `IDLE`：空闲时间，用户多久没输入了
  - `JCPU`：该终端上所有进程累计使用的 CPU 时间
  - `PCPU`：当前正在运行的进程使用的 CPU 时间
  - `WHAT`：当前正在运行的命令
