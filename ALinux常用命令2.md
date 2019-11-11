## 一、命令
#### 1. NTP服务
```bash
service --status-all
apt-get install ntp
mkdir /etc/sysconfig && echo 'Zone=Asia/Shanghai' > /etc/sysconfig/clock
hwclock -w
```