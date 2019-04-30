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
yum install -y net-tools
yum install -y sysstat
yum install -y atsar
yum install -y rpm
yum install -y zip
yum install -y gzip
yum install -y curl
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
## 5.docker
1. docker镜像更改
```
yum remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-selinux docker-engine-selinux  docker-engine
yum install -y yum-utils device-mapper-persistent-data lvm2
yum-config-manager --add-repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo ##修改在目录下修改文件名
yum-config-manager --add-repo https://mirrors.ustc.edu.cn/docker-ce/linux/centos/docker-ce.repo ##修改在目录下修改文件名
curl -sSL https://get.daocloud.io/daotools/set_mirror.sh | sh -s http://ef017c13.m.daocloud.io
```
2. nexus v2/v3 安装
> v2 安装
```
docker run -d -p 8081:8081 --name nexus sonatype/nexus:oss
docker ps -l
curl http://localhost:8081/nexus/service/local/status
docker build --rm=true --tag=sonatype/nexus .
docker logs -f nexus
```
> v3 安装
```
docker run -d -p 8081:8081 --name nexus sonatype/nexus3
curl -u admin:admin123 http://localhost:8081/service/metrics/ping
docker build --rm=true --tag=sonatype/nexus3 .
rspec [--backtrace] spec/Dockerfile_spec.rb
docker logs -f nexus
```