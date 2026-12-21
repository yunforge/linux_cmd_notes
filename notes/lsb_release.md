`lsb_release`：用于查询 Linux 发行版 LSB 信息。

一句话：`lsb_release` 用来显示当前系统是哪个发行版、版本号、代号，以及是否符合 LSB 规范。

```bash
$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 22.04.3 LTS
Release:        22.04
Codename:       jammy
```

| 字段 | 含义 |
| --- | --- |
| Distributor ID |	发行版标识，如 Ubuntu、Debian、CentOS |
| Description	| 完整描述，通常是发行版全名和版本|
| Release |	版本号 |
| Codename | 发行版代号，如 Ubuntu 的 jammy、Debian 的 bookworm |
| No LSB modules are available. | 表示没有安装 LSB 模块，或系统不完整支持 LSB |
