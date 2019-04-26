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
## 4.jdk安装openjdk
```
yum install -y java-1.8.0-openjdk.x86_64
```
> 查看JDK目录
```
 ls -lrt /etc/alternatives/java 
```
> 安装jdk命令
```
 yum list |grep jdk-devel
 # 找对应版本安装如下
 yum install -y java-1.8.0-openjdk-devel.x86_64
```