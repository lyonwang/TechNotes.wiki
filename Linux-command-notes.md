### How Do I Find Out My Linux Distribution name and version

```bash
[lyonwang@UAT-Graylog ~]$ cat /etc/*-release
CentOS Linux release 7.2.1511 (Core)
NAME="CentOS Linux"
VERSION="7 (Core)"
ID="centos"
ID_LIKE="rhel fedora"
VERSION_ID="7"
PRETTY_NAME="CentOS Linux 7 (Core)"
ANSI_COLOR="0;31"
CPE_NAME="cpe:/o:centos:centos:7"
HOME_URL="https://www.centos.org/"
BUG_REPORT_URL="https://bugs.centos.org/"

CENTOS_MANTISBT_PROJECT="CentOS-7"
CENTOS_MANTISBT_PROJECT_VERSION="7"
REDHAT_SUPPORT_PRODUCT="centos"
REDHAT_SUPPORT_PRODUCT_VERSION="7"

CentOS Linux release 7.2.1511 (Core)
CentOS Linux release 7.2.1511 (Core)

```

### How Do I Find Out My Kernel Version?

```bash
[lyonwang@UAT-Graylog ~]$ uname -a
Linux UAT-Graylog 3.10.0-327.el7.x86_64 #1 SMP Thu Nov 19 22:10:57 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux
```

### How Do I Find Out My Linux Kernel version and GCC version used to build?

```bash
[lyonwang@UAT-Graylog ~] cat /proc/version
Linux version 3.10.0-327.el7.x86_64 (builder@kbuilder.dev.centos.org) (gcc version 4.8.3 20140911 (Red Hat 4.8.3-9) (GCC) ) #1 SMP Thu Nov 19 22:10:57 UTC 2015
```

### How Do I Install Package for CentOS?

```bash
yum install perf
```

### How CentOS 7 add user with sudo permission?

```bash
sudo adduser mynewuser
sudo passwd mynewuser
sudo visudo
mynewuser ALL=(ALL) ALL
```