# 一、系统
## 1.源镜像配置
OS | Vesion |  Image  | LTS
-|-|-|-
Ubuntu | 22.04 | -| √
Ubuntu | 21.10 | -| x
Ubuntu | 21.04 | hirsute| x
Ubuntu | 20.10 | groovy | x
Ubuntu | 20.04 | focal | √
Ubuntu | 19.10 | eoan | x
Ubuntu | 19.04 | disco | x
Ubuntu | 18.10 | cosmic | x
Ubuntu | 18.04 | bionic | √
Ubuntu | 17.10 | artful | x
Ubuntu | 17.04 | zesty  | x
Ubuntu | 16.10 | yakkety| x
Ubuntu | 16.04 | xenial | √
Ubuntu | 15.10 | wily   | x
Ubuntu | 15.04 | vivid  | x
Ubuntu | 14.04 | trusty | √
Ubuntu | 12.04 | precise | √
##### 查看系统版本
```
lsb_release -a
```
输出
```
root@server:~# lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 20.04.1 LTS
Release:	20.04
Codename:	focal
```
```
vim /etc/apt/sources.list
```
> 默认源：http://archive.ubuntu.com/ubuntu
### v16.04
```
# tsinghua
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ xenial main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ xenial-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ xenial-backports main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ xenial-security main restricted universe multiverse
# deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ xenial-proposed main restricted universe multiverse

# aliyun
deb http://mirrors.aliyun.com/ubuntu/ xenial main
deb http://mirrors.aliyun.com/ubuntu/ xenial-updates main
deb http://mirrors.aliyun.com/ubuntu/ xenial universe
deb http://mirrors.aliyun.com/ubuntu/ xenial-updates universe
deb http://mirrors.aliyun.com/ubuntu/ xenial-security main
deb http://mirrors.aliyun.com/ubuntu/ xenial-security universe
```
### v18.04
```
# tsinghua
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ bionic main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ bionic-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ bionic-backports main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ bionic-security main restricted universe multiverse
# deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ bionic-proposed main restricted universe multiverse

# aliyun
deb http://mirrors.aliyun.com/ubuntu/ bionic main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ bionic-security main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ bionic-updates main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ bionic-proposed main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ bionic-backports main restricted universe multiverse
```
### v19.04
```
# tsinghua
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ disco main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ disco-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ disco-backports main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ disco-security main restricted universe multiverse
# deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ disco-proposed main restricted universe multiverse

# aliyun
deb http://mirrors.aliyun.com/ubuntu/ disco main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ disco-security main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ disco-updates main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ disco-proposed main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ disco-backports main restricted universe multiverse
```
### v19.10
```
# tsinghua
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ eoan main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ eoan-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ eoan-backports main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ eoan-security main restricted universe multiverse
# deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ eoan-proposed main restricted universe multiverse

# aliyun
deb http://mirrors.aliyun.com/ubuntu/ eoan main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ eoan-security main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ eoan-updates main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ eoan-proposed main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ eoan-backports main restricted universe multiverse
```
### v20.04
```
#tsinghua
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal main restricted universe multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates main restricted universe multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-backports main restricted universe multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-security main restricted universe multiverse
#deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-proposed main restricted universe multiverse

#aliyun
deb http://mirrors.aliyun.com/ubuntu/ focal main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ focal-security main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ focal-updates main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ focal-backports main restricted universe multiverse
#deb http://mirrors.aliyun.com/ubuntu/ focal-proposed main restricted universe multiverse

#tencent
deb http://mirrors.cloud.tencent.com/ubuntu/ focal main restricted universe multiverse
deb http://mirrors.cloud.tencent.com/ubuntu/ focal-security main restricted universe multiverse
deb http://mirrors.cloud.tencent.com/ubuntu/ focal-updates main restricted universe multiverse
deb http://mirrors.cloud.tencent.com/ubuntu/ focal-backports main restricted universe multiverse
#deb http://mirrors.cloud.tencent.com/ubuntu/ focal-proposed main restricted universe multiverse

# 163
deb http://mirrors.163.com/ubuntu/ focal main restricted universe multiverse
deb http://mirrors.163.com/ubuntu/ focal-security main restricted universe multiverse
deb http://mirrors.163.com/ubuntu/ focal-updates main restricted universe multiverse
deb http://mirrors.163.com/ubuntu/ focal-backports main restricted universe multiverse
#deb http://mirrors.163.com/ubuntu/ focal-proposed main restricted universe multiverse
```
## 2.软件更新/系统全部更新
```
apt-get clean all
apt-get update --fix-missing
apt list --upgradable
apt-get dist-upgrade -y
```
> 系统清理
```
apt-get autoremove -y
apt-get autoclean -y
```
> 卸载软件
```
apt-get autoremove --purge -y xxx
```
> 系统升级
```
apt-get dist-upgrade -y
do-release-upgrade
或
apt upgrade -y
do-release-upgrade --allow-third-party -q -d
```
> 若版本不是LTS，无法升级则修改源为低版本的LTS再升级
- 关闭防火墙：通过crontab -e添加@reboot systemctl stop ufw  > /dev/null 2>&1进行关闭（/var/spool/cron/crontabs/root）
## 3.通用插件
- 常用插件
```vim
apt-get install -y net-tools sysstat htop glances zip gzip curl aptitude apt-transport-https ca-certificates mercurial  nfs-common dos2unix

```
- JDK安装
```vim
apt-get install -y openjdk-8-jdk-headless openjdk-8-jdk gedit
```
## 4.兼容依赖安装
```
curl -sSL https://get.docker.com/ | sh
aptitude install -y docker.io
```
> 事件说明
- aptitude也会想apt那样检测到依赖冲突，然后给出一个解决方案将会自动降级安装依赖的软件（如果是一系列软件版本过高的话），这个时候选择同意基本都可以安装成功,不过唯一美中不足的问题在于，这样安装之后的软件版本会比较低,不过好在确实可以用了。
- aptitude在删除一个包时，会同时删除本身所依赖的包。这样，系统中不会残留无用的包，整个系统更为干净
## 5.彩蛋小货车
```
apt-get install sl
sl
```
## 6.Docker升级
```
systemctl stop docker
apt-get autoremove --purge -y docker-ce
rm -rf /usr/share/bash-completion/completions/docker
rm -rf /usr/bin/docker*
rm -rf /usr/libexec/docker
rm -rf /etc/init.d/docker
rm -rf /etc/default/docker
rm -rf /etc/init/docker.conf
rm -rf /run/docker.sock
rm -rf /var/lib/docker
rm -rf /etc/docker
rm -rf /var/lib/systemd/deb-systemd-helper-enabled/*/docker*
rm -rf /var/lib/systemd/deb-systemd-helper-enabled/docker*
rm -rf /var/crash/docker*
rm -rf /var/cache/apt/archives/docker*
rm -rf /usr/share/doc/docker*
rm -rf /usr/share/fish/vendor_completions.d/docker.fish
rm -rf /usr/share/man/*/docker*
rm -rf /usr/lib/systemd/system/docker*
chattr -R -i /sys/fs/cgroup/*/*/docker*/*
rm -rf /sys/fs/cgroup/*/*/docker*
rm -rf /etc/systemd/system/*/docker*
rm -rf /var/lib/systemd/deb-systemd-helper-enabled/*/containerd*
rm -rf /var/lib/systemd/deb-systemd-helper-enabled/containerd*
rm -rf /var/lib/containerd
rm -rf /usr/share/doc/containerd*
rm -rf /usr/share/man/*/containerd*
rm -rf /usr/bin/containerd*
rm -rf /usr/lib/systemd/system/containerd*
rm -rf /etc/systemd/system/*/containerd*
rm -rf /etc/containerd
rm -rf /run/containerd
rm -rf /opt/containerd
systemctl daemon-reload
#apt-get purge docker.io
# find / -name docker*
# apt-get install -y docker.io
# apt-get remove docker docker-engine docker.io containerd runc
curl -fsSL https://get.docker.com/ | sh
```
```
apt-get update
apt-get install -y apt-transport-https ca-certificates curl
curl -fsSL "https://download.docker.com/linux/ubuntu/gpg" | apt-key add
#echo "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable" > /etc/apt/sources.list.d/docker.list
#echo "deb [arch=amd64] https://download.docker.com/linux/ubuntu disco stable" > /etc/apt/sources.list.d/docker.list
#echo "deb [arch=amd64] https://download.docker.com/linux/ubuntu eoan stable" > /etc/apt/sources.list.d/docker.list
echo "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable" > /etc/apt/sources.list.d/docker.list
apt-get update
apt-get install -y --no-install-recommends docker-ce
#apt-get install -y --no-install-recommends containerd
#apt-get install -y --no-install-recommends docker-ce  docker-ce-cli containerd
#systemctl daemon-reload & systemctl restart containerd & systemctl restart docker
docker version
```
## 7.K8S升级
```
ufw disable
swapoff -a
```
```
apt-get update
apt-get install -y apt-transport-https ca-certificates curl
curl -fsSL "https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg" | apt-key add
echo "deb https://mirrors.aliyun.com/kubernetes/apt/ kubernetes-yakkety main" > /etc/apt/sources.list.d/kubernetes.list
apt-get update
apt-get install -y kubelet kubeadm kubectl
```
## 8.Microk8s升级
```
snap install microk8s --classic 
microk8s.start
microk8s.stop
```
> 如启动不起来
```
#修改pod的sandbox
pod的sandbox 默认是 k8s.gcr.io/pause:3.1，这个镜像是无法获取的。需要将sandbox修改为国内可以获取的镜像。

修改/var/snap/microk8s/current/args/kubelet。 添加--pod-infra-container-image=s7799653/pause:3.1
修改/var/snap/microk8s/current/args/containerd-template.toml的plugins -> plugins.cri -> sandbox_image为s7799653/pause:3.1
重启服务 
```
## 9.K3S升级
```
curl -sfL https://get.k3s.io | sh -
```
```
#看一下执行命令

```
```
 kubectl get nodes
```
# 二、第三方软件
## 1.FTP安装
```vim
apt-get install -y vsftpd
```
修改配置(/etc/vsftpd.conf)
```vim
#允许匿名访问
anonymous_enable=YES
#匿名目录
anon_root=/data/logs
no_anon_password=YES
```
重启服务
```vim
#/etc/init.d/vsftpd restart
systemctl restart vsftpd
systemctl status vsftpd
```
访问服务: ftp://127.0.0.1
## 2.nfs共享服务
- 安装
```vim
apt-get install -y nfs-kernel-server
```
- 配置(/etc/exports)
```vim
#共享目录
/data	172.21.32.*(rw,sync,no_subtree_check,no_root_squash)
/data1	172.21.32.0/24(rw,sync,no_subtree_check,no_root_squash)
```
- 重启服务
```vim
#/etc/init.d/nfs-kernel-server	restart
systemctl restart nfs-kernel-server
systemctl status nfs-kernel-server
```
- 查看nfs服务是否开启
```vim
showmount -e
```
- 查看nfs指标状态
```vim
nfsstat -m, --mounts
nfsstat -c, --client
nfsstat -s, --server
```
> 这里需要注意的是，将文件系统挂载到嵌入式linux目标版时，由于这里使用的ubuntu版本是19的，ubuntu 17.10之后的nfs默认就只支持协议3和协议4，但是uboot默认启动的是协议2，要想让nfs支持协议2，就得在/etc/default/nfs-kernel-server添加RPCNFSDOPTS="--nfs-version 2,3,4 --debug --syslog"，然后重新启动nfs服务。（vim /etc/default/nfs-kernel-server 最后追加）
## 3.MySQL
> 卸载
```
apt-get autoremove --purge -y mysql-server
apt-get autoremove --purge -y mysql-server-*
apt-get autoremove --purge -y mysql-client
apt-get autoremove --purge -y mysql-client-*
apt-get remove -y mysql-common
dpkg -l |grep ^rc|awk '{print $2}' |sudo xargs dpkg -P 
rm -rf /etc/mysql
rm -rf /var/lib/mysql
apt autoremove -y
apt autoclean -y

rm -rf /var/lib/dpkg/info
mkdir /var/lib/dpkg/info 
apt-get upgrade
```
> 集群卸载
```
rm -rf /usr/local/bin/ndb*
rm -rf /etc/rc.d/init.d/mysql.server
rm -rf /etc/init.d/mysqld
rm -rf /usr/local/mysql
rm -rf /usr/local/mysql-cluster-8.0.21-linux-glibc2.12-x86_64/
rm -rf /var/lib/mysql-cluster
```
> 安装
```vim
apt-get install mysql-server mysql-client
netstat -tap | grep mysql
```
配置root用户
```
mysql -u root -p
```
```sql
INSERT INTO `mysql`.`user`(`Host`, `User`, `Select_priv`, `Insert_priv`, `Update_priv`, `Delete_priv`, `Create_priv`, `Drop_priv`, `Reload_priv`, `Shutdown_priv`, `Process_priv`, `File_priv`, `Grant_priv`, `References_priv`, `Index_priv`, `Alter_priv`, `Show_db_priv`, `Super_priv`, `Create_tmp_table_priv`, `Lock_tables_priv`, `Execute_priv`, `Repl_slave_priv`, `Repl_client_priv`, `Create_view_priv`, `Show_view_priv`, `Create_routine_priv`, `Alter_routine_priv`, `Create_user_priv`, `Event_priv`, `Trigger_priv`, `Create_tablespace_priv`, `ssl_type`, `ssl_cipher`, `x509_issuer`, `x509_subject`, `max_questions`, `max_updates`, `max_connections`, `max_user_connections`, `plugin`, `authentication_string`, `password_expired`, `password_last_changed`, `password_lifetime`, `account_locked`) VALUES ('%', 'root', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', 'Y', '', '', '', '', 0, 0, 0, 0, 'mysql_native_password', '*81F5E21E35407D884A6CD4A731AEBFB6AF209E1B', 'N', '2019-10-14 13:29:57', NULL, 'N');


update mysql.user set authentication_string=password('root') where user='root';
grant all on *.* to root@'%' identified by 'root' with grant option;
grant grant option on *.* to `root`@`%`;
flush privileges;
```
> MySQL8
```sql
INSERT INTO `mysql`.`user` (`Host`, `User`, `ssl_cipher`, `x509_issuer`,`x509_subject`,`plugin`, `authentication_string`) VALUES ('%', 'root', '','','','mysql_native_password', '*81F5E21E35407D884A6CD4A731AEBFB6AF209E1B') ;
flush privileges;
grant all on *.* to root@'%';
grant grant option on *.* to `root`@`%`;
flush privileges;
```
配置外网访问
```vim
vim /etc/mysql/mysql.conf.d/mysqld.cnf
注掉 bind-address		= 127.0.0.1
service mysql restart
```
优化
```conf
server-id       = 101
log-bin = mysql-bin
binlog-format   = ROW
max_connections = 1000
connect_timeout = 30
default-time-zone       = '+8:00'
max_binlog_size = 100M
sync_binlog     = 500
innodb_flush_log_at_trx_commit  = 2

log_timestamps                 = SYSTEM
lower_case_table_names         = 1
expire_logs_days        = 3

skip-host-cache
skip-name-resolve
```
> 注:8.0不支持lower_case_table_names且expire_logs_days为binlog_expire_logs_seconds      = 259200
```
#mysql8.0+若支持lower_case_table_names执行如下操作
rm -rf /var/lib/mysql/*
/usr/sbin/mysqld --initialize-insecure --user=mysql --lower-case-table-names=1
```
> MySQL数据目录:/var/lib/mysql
```
systemctl restart mysql
systemctl status mysql
```
### 集群
#### 1) 解压安装
> 所有机器上执行
```
mkdir -p /usr/local/mysql
tar -C /usr/local/mysql -zxvf mysql-cluster-8.0.21-linux-glibc2.12-x86_64.tar.gz
cd /usr/local/mysql
mv mysql-cluster-8.0.21-linux-glibc2.12-x86_64 mysql-cluster
cp -vr mysql-cluster ./mysqld

#创建mysql用户及组
groupadd mysql
useradd -g mysql -s /bin/false mysql
```
- 数据/SQL节点
```
cd /usr/local/mysql/mysqld
# 初始化数据
./bin/mysqld  --initialize-insecure --lower-case-table-names=1
# 注：lower-case-table-names=1必须在my.cnf中体现
#授权
echo "">error.log
chown -R root .
chown -R mysql data
chgrp -R mysql .
chmod -R 777 data
chmod -R 777 error.log

cp bin/ndbd /usr/local/bin/ndbd
cp bin/ndbmtd /usr/local/bin/ndbmtd
cp bin/ndb_config /usr/local/bin
chmod +x /usr/local/bin/ndb*
```
- 管理节点ndb
```
cd /usr/local/mysql/mysql-cluster
cp bin/ndb_mgm* /usr/local/bin

chmod +x /usr/local/bin/ndb_mgm*
mkdir -p /usr/local/mysql/mysql-cluster/mgrdata
mkdir -p /usr/local/mysql/mysql-cluster/data
mkdir -p /usr/local/mysql/mysql-cluster/BACKUP/mgrdata
mkdir -p /usr/local/mysql/mysql-cluster/BACKUP/data
```
#### 2) 配置
 -  管理节点(/usr/local/mysql/mysql-cluster/cluster.cnf)
```cnf
[NDBD DEFAULT]    
NoOfReplicas=3
TcpBind_INADDR_ANY=true
DataMemory=2G
MinFreePct=20
StringMemory=50
MaxAllocate=512M
DiskSyncSize=4M
MaxNoOfTables=20320
MaxNoOfAttributes=100000
MaxNoOfOrderedIndexes=3072
MaxNoOfConcurrentTransactions=409600
MaxNoOfConcurrentOperations=3276800
MaxDiskWriteSpeed=100M
SchedulerExecutionTimer=0
DataDir=/usr/local/mysql/mysql-cluster/data
BackupDataDir=/usr/local/mysql/mysql-cluster/BACKUP/data

# Mgr Node Default Options
[NDB_MGMD DEFAULT]
DataDir=/usr/local/mysql/mysql-cluster/mgrdata
# Mgr Node Options
[NDB_MGMD]
HostName=ics-server160
[NDB_MGMD]
HostName=ics-server161
[NDB_MGMD]
HostName=ics-server162

# Data Node Options
[NDBD]
HostName=ics-server160
[NDBD]                  
HostName=ics-server161
[NDBD]                  
HostName=ics-server162

# SQL Node Options
[MYSQLD]               
HostName=ics-server160
[MYSQLD]
HostName=ics-server161
[MYSQLD]
HostName=ics-server162

```
- 数据/SQL节点(/usr/local/mysql/mysqld/my.cnf)
```
#
# The MySQL database server configuration file.
#
# One can use all long options that the program supports.
# Run program with --help to get a list of available options and with
# --print-defaults to see which it would actually understand and use.
#
# For explanations see
# http://dev.mysql.com/doc/mysql/en/server-system-variables.html

# Here is entries for some specific programs
# The following values assume you have at least 32M ram

[mysqld]
# cluster connect
ndbcluster   
ndb-connectstring=172.21.32.36,172.21.32.37,172.21.32.38

default_storage_engine  =ndbcluster
default_tmp_storage_engine =ndbcluster
#
# * Basic Settings
#
user		= mysql
# pid-file	= /var/run/mysqld/mysqld.pid
# socket	= /var/run/mysqld/mysqld.sock
port		= 3306
datadir	= /usr/local/mysql/mysqld/data


# If MySQL is running as a replication slave, this should be
# changed. Ref https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_tmpdir
# tmpdir		= /tmp
#
# Instead of skip-networking the default is now to listen only on
# localhost which is more compatible and is not less secure.
#bind-address		= 127.0.0.1
#
# * Fine Tuning
#
key_buffer_size		= 16M
# max_allowed_packet	= 64M
# thread_stack		= 256K

# thread_cache_size       = -1

# This replaces the startup script and checks MyISAM tables if needed
# the first time they are touched
#myisam-recover-options  = BACKUP

# max_connections        = 151

# table_open_cache       = 4000

#
# * Logging and Replication
#
# Both location gets rotated by the cronjob.
#
# Log all queries
# Be aware that this log type is a performance killer.
# general_log_file        = /var/log/mysql/query.log
# general_log             = 1
#
# Error log - should be very few entries.
#
log_error = /usr/local/mysql/mysqld/error.log
#
# Here you can see queries with especially long duration
# slow_query_log		= 1
# slow_query_log_file	= /var/log/mysql/mysql-slow.log
# long_query_time = 2
# log-queries-not-using-indexes
#
# The following can be used as easy to replay backup logs or for replication.
# note: if you are setting up a replication slave, see README.Debian about
#       other settings you may need to change.
# server-id		= 1
# log_bin			= /var/log/mysql/mysql-bin.log
# binlog_expire_logs_seconds	= 2592000
#server-id       = 100
log-bin = mysql-bin
#binlog-format   = ROW
max_connections = 1000
connect_timeout = 30
default-time-zone       = '+8:00'
max_binlog_size = 100M
sync_binlog     = 500
innodb_flush_log_at_trx_commit  = 2

log_timestamps                 = SYSTEM
lower_case_table_names         = 1
binlog_expire_logs_seconds      = 259200

innodb_lock_wait_timeout	=500
log_bin_trust_function_creators =1

eq_range_index_dive_limit=100000

tmp_table_size  =256M
max_heap_table_size     = 256M

max_prepared_stmt_count=16382
# 0-8M,default:1K
max_sort_length=1K
# 32K-18446744073709551615,default:256K
sort_buffer_size=256K
# 1K-1M ,default:16K
net_buffer_length=1M
# ulimit -n
open_files_limit=5000
# 1K-3G,default:8K
query_alloc_block_size=8K
# 1K-128K.default:8K
transaction_alloc_block_size=128K
# 8K-18446744073709551615,default:8K
query_prealloc_size=16M
# select_into_buffer_size|sql_buffer_result, support_version:8.0.22+
# 8K-1G,default:128K
select_into_buffer_size=128K
sql_buffer_result=ON
# This variable is available only if the thread pool plugin is enabled.
# 1-512,default:16
thread_pool_size=512
# This variable is available only if the thread pool plugin is enabled.
# 4-600,default:6
thread_pool_stall_limit=600


skip-host-cache
skip-name-resolve
# binlog_do_db		= include_database_name
# binlog_ignore_db	= include_database_name

```
> 注： server-id对应每个服务器不一样
#### 3) 启动
- 管理节点
```
mkdir -p /usr/local/mysql/mysql-cluster/data
mkdir -p /usr/local/mysql/mysql-cluster/mgrdata
ndb_mgmd -f /usr/local/mysql/mysql-cluster/cluster.cnf --ndb-nodeid=1 --initial --reload
# 参数  --ndb-nodeid=1(节点ID) --reload(节点重新加载) --initial(初始化或重新初始化)
```
查看集群状态
```
ndb_mgm -e SHOW
```
关闭
```
ndb_mgm -e shutdown
```
> 注：若错误信息：ndb_mgmd: error while loading shared libraries: libtinfo.so.5: cannot open shared object file: No such file or directory，解决方案如下：
```
#查看依赖
ls /lib/x86_64-linux-gnu/libtinfo.so.*
# 检索本地依赖
apt install mlocate
locate libtinfo.so.5
#从检索目录拷贝
cp /snap/core/7917/lib/x86_64-linux-gnu/libtinfo.so.5 /lib/x86_64-linux-gnu/
```
查看集群参数值
```
ndb_config --diff-default --query=type,MaxNoOfConcurrentOperations,MaxNoOfConcurrentTransactions
```
- 数据节点
```
ndbd --ndb-connectstring=172.21.32.36,172.21.32.37,172.21.32.38
```
- SQL节点
```
cd /usr/local/mysql/mysqld
cp support-files/mysql.server ./mysql
chmod +x mysql
#修改数据路径(vim mysql)中的basedir=/usr/local/mysql/mysqld
cp mysql /etc/init.d/
chmod +x /etc/init.d/mysql

#启动
./mysql start

#添加访问用户
./bin/mysql -hlocalhost -uroot
```
> 启动报错：Could not open unix socket lock file /tmp/mysql.sock.lock 则删除/tmp/mysql*

MySQL常见错误及解决办法：
----------------------
- 问题1：
```
 * MySQL server PID file could not be found!
Starting MySQL
 * Couldn't find MySQL server (/usr/local/mysql/bin/mysqld_safe)
```
解决办法： 修改mysql.server中basedir为MySQL目录
- 问题2：
```
 mysqldump: Couldn't execute 'SELECT COLUMN_NAME,JSON_EXTRACT(HISTOGRAM, '$."number-of-buckets-specified"')FROM information_schema.COLUMN_STATISTICS
': Unknown table 'column_statistics' in information_schema (1109)
```
解决办法： (禁用--column-statistics=0)
```
mysqldump --column-statistics=0 -h 127.0.0.1 -P 3306 -uroot -proot test > ${mysql_bak_dir}/test.sql
```
- 问题3：
```
mysqldump: Got error: 2026: SSL connection error: error:1425F102:SSL routines:ssl_choose_client_version:unsupported protocol when trying to connect
```
解决办法： (禁用--ssl-mode=DISABLED)
```
mysqldump --column-statistics=0 --ssl-mode=DISABLED -h 127.0.0.1 -P 3306 -uroot -proot test > ${mysql_bak_dir}/test.sql
```
- 问题4：
```
mysqldump: Got error: 1044: Access denied for user 'root'@'%' to database 'test' when using LOCK TABLES
```
解决办法： (禁用--skip-lock-tables)
```
mysqldump --column-statistics=0 --ssl-mode=DISABLED --skip-lock-tables -h 127.0.0.1 -P 3306 -uroot -proot test > ${mysql_bak_dir}/test.sql
```
- 问题5：
```
Error OS signal received(Internal error, programming error or missing error
```
解决办法： 
```
DataMemory 过大导致，其大小*3(管理节点、数据节点、SQL节点)后不能超过free -h 中free的大小
```
- 问题6：
```
集群在使用一段时间后无法创建表，增加字段或者增加索引
```
解决办法： 
```
	创建集群时，在cluster.cnf中配置了相关的一些参数，如下：
 
	1、参数含义如下：
	MaxNoOfTables=20320	最大可创建表的数量
	MaxNoOfAttributes=100000	最大可创建属性数量
	MaxNoOfOrderedIndexes=3072	最大可创建索引数量
	2、可通过如下命令查看当前集群的参数配置，命令会返回当前所有节点配置的值
	ndb_config -q MaxNoOfTables
	ndb_config -q MaxNoOfAttributes
	ndb_config -q MaxNoOfOrderedIndexes
	3、修改配置：
	修改配置前请注意备份数据（SQL脚本或每个节点的mysql文件夹）；
	停止当前所有的管理节点；
	修改参数配置（具体参数值的大小可根据实际的环境配置和需求进行调整）；
	重新启动管理节点：ndb_mgmd -f /usr/local/mysql/mysql-cluster/cluster.cnf –initial
	管理节点启动后使用第二步的命令查看参数是否生效
	最后再执行mysql.sh重启其余的节点

```
