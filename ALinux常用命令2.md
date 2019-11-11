## 一、命令
#### 1. NTP服务
```bash
service --status-all
apt-get install -y ntp
```
```vim
mkdir /etc/sysconfig && echo 'Zone=Asia/Shanghai' > /etc/sysconfig/clock
timedatectl set-ntp 1
hwclock -w
hwclock --localtime --systohc
systemctl restart systemd-timesyncd.service
timedatectl
```