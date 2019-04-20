## 1.数据源
```
cd /etc/yum.repos.d
wget http://mirrors.aliyun.com/repo/Centos-7.repo CentOS7-Base-aliyun.repo
```
## 2.更新数据源
```
yum clean all 
yum makecache 
yum update
```