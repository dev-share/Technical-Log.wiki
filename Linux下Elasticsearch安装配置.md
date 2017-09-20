1.下载tar包

2.解压tar包

3.配置环境变量

**sudo vi /etc/profile**

#ES setting

ELK_VERSION=5.6.1

ES_HOME=/home/elk/elasticsearch-$ELK_VERSION

KIBANA_HOME=/home/elk/kibana-$ELK_VERSION

LS_HOME=/home/elk/logstash-$ELK_VERSION

PATH=$PATH:$ES_HOME/bin:$KIBANA_HOME/bin:$LS_HOME/bin

export ES_HOME KIBANA_HOME LS_HOME PATH


**source /etc/profile**

4.设置系统文件数(root用户)

**vi /etc/security/limits.conf**

 user            soft    nofile          65536

 user            hard    nofile          131072

 user            soft    nproc           2048

 user            hard    nproc           4096

5.设置系统最大map数

**vi /etc/sysctl.conf**

 vm.max_map_count=262144

**sysctl -p**
