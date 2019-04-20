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
yum upgrade
```
## 3.常用插件
```
yum -y install net-tools
yum install sysstat
yum install atsar
yum install rpm
yum install zip
yum install gzip
yum install curl
```