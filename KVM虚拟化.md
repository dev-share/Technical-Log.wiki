### 1.	检查主机是否支持虚拟化
```
egrep '(vmx|svm)' /proc/cpuinfo
#如果有输出信息则支持
apt install -y cpu-checker
kvm-ok
``` 
### 2.	查看系统内核KVM模块
```
lsmod | grep kvm
``` 
### 3.	Ubuntu下安装
```
apt-get install -y qemu qemu-kvm
apt-get install -y libvirt-daemon-system  libvirt-daemon  bridge-utils
apt-get install -y virtinst virt-manager  virt-viewer
```
kvm安装成功后会有/dev/kvm，再来查看下KVM是否安装成功,执行： 
```
virsh list --all
brctl show
```
### 4.	libvirtd后台启动
```
systemctl enable libvirtd
systemctl restart libvirtd
systemctl status libvirtd
```
### 5. 配置网络
- 物理机网络
```
network:
    version: 2
    ethernets:
        eno1:
            dhcp4: false
        eno2:
            dhcp4: true
        eno3:
            dhcp4: true
        eno4:
            dhcp4: true
    bridges:
         virbr1:
            dhcp4: true
         vbr0:
            interfaces: [eno2]
            addresses:
                - 172.21.32.59/24
            gateway4: 172.21.32.254
            nameservers:
                addresses: [172.21.100.15, 172.21.100.11]
         vbr128:
            interfaces: [eno3]
            addresses:
                - 128.0.0.210/16
            routes:
                - to: 128.0.0.0/16
                  via: 128.0.0.254
         vbr129:
            interfaces: [eno4]
            addresses:
                - 129.0.0.210/16
            routes:
                - to: 129.0.0.0/16
                  via: 129.0.0.254
```
- 虚拟机网络
```
network:
    version: 2
    ethernets:
        ens3:
            dhcp4: true
            addresses: [172.21.32.160/24]
            gateway4: 172.21.32.254
            nameservers:
                addresses: [172.21.100.15,172.21.100.11]
            routes:
                - to: 172.21.0.0/16
                  via: 172.21.32.254
        ens4:
            dhcp4: false
            addresses:
                - 128.0.0.160/16
            routes:
                - to: 128.0.0.0/16
                  via: 128.0.0.254
        ens5:
            dhcp4: false
            addresses:
                - 129.0.0.160/16
            routes:
                - to: 129.0.0.0/16
                  via: 129.0.0.254
        ens6:
            dhcp4: false
            addresses: [192.168.122.160/24]
            gateway4: 192.168.122.1
            nameservers:
                    addresses: [192.168.122.1]
        ens11:
            dhcp4: false
            addresses: [192.168.32.160/24]
            gateway4: 192.168.32.254
            nameservers:
                    addresses: [192.168.32.254]
    bonds:
        bond0:
            addresses: [10.32.0.160/24]
            gateway4: 10.32.0.254
            nameservers:
                    addresses: [10.32.0.254]
            interfaces: [ens6,ens11]
```