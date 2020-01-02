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
#### 2. Ubuntu的root登录
```vim
sudo su
vim /etc/ssh/sshd_config

# 在 sshd_config 文件里的 “Authentication” 部分加上以下内容
PermitRootLogin yes
# 完成以后退出 vim 并保存

service sshd restart # 重启 ssh 服务以应用更改
passwd root # 直接修改 Root 用户的密码
这样重新登陆 ssh 就可以用 Root 登陆了。
```
#### 3. 添加USB网卡
- Ubuntu网卡
```vim
#查询网卡列表
ls /sys/class/net
#如网卡为eno1，enx00e04c361a14
vim /etc/netplan/50-cloud-init.yaml
#信息如下：
network:
    ethernets:
        eno1:
            dhcp4: true
        enx00e04c361a14:
            dhcp4: true
    version: 2
#应用网卡
netplan --debug apply
```