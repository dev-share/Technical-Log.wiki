# 一、安装配置
1.下载tar包

2.解压tar包
```
mkdir -p /opt/deploy/data
tar -C /opt/deploy/data -zxvf elasticsearch-6.8.6.tar.gz
mv /opt/deploy/data/elasticsearch-6.8.6 /opt/deploy/data/elasticsearch
```
3.配置环境变量

**sudo vi /etc/profile**

#ES setting

ELK_VERSION=6.8.6

ES_HOME=/home/elk/elasticsearch-$ELK_VERSION

KIBANA_HOME=/home/elk/kibana-$ELK_VERSION

LS_HOME=/home/elk/logstash-$ELK_VERSION

PATH=$PATH:$ES_HOME/bin:$KIBANA_HOME/bin:$LS_HOME/bin

export ES_HOME KIBANA_HOME LS_HOME PATH


**source /etc/profile**

# 二、性能优化

1）内存优化(系统内存的50%，最大32G)

-Xmx8g -Xms8g

2）内存锁定以及文件句柄优化

**vi /etc/security/limits.conf**

 user            soft    nofile          65536

 user            hard    nofile          131072

 user            soft    nproc           2048

 user            hard    nproc           4096

 user            soft    memlock         unlimited

 user            hard    memlock         unlimited

3）禁止交换区和最大映射文件数

**vi /etc/sysctl.conf**

 vm.swappiness=1

 net.core.somaxconn=65535

 vm.max_map_count=262144

 fs.file-max=518144

**sysctl -p**

4）设置索引刷新时间

PUT /my_logs
{
  "settings": {
    "refresh_interval": "30s"  
  }
}

PUT /my_index/_settings
{
    "index.translog.durability": "async",
    "index.translog.sync_interval": "5s"
}

5）集群单播优化(elasticsearch.yml)
 
#---------------------------------- Cluster -----------------------------------

 cluster.name: elasticsearch

#------------------------------------ Node ------------------------------------

 node.name: elasticsearch-node1

#----------------------------------- Paths ------------------------------------

#----------------------------------- Memory -----------------------------------

bootstrap.memory_lock: true

bootstrap.system_call_filter:false

#---------------------------------- Network -----------------------------------

#network.host: 192.168.0.1

 http.port: 9200

http.compression: true

transport.tcp.port: 9300

transport.tcp.compress: true

#--------------------------------- Discovery ----------------------------------

#discovery.zen.minimum_master_nodes: 3

 discovery.zen.ping_timeout: 10s 

 discovery.zen.fd.ping_retries: 3 

 discovery.zen.fd.ping_interval: 3s 

 discovery.zen.fd.ping_timeout: 30s

#---------------------------------- Gateway -----------------------------------

#gateway.recover_after_nodes: 3

#---------------------------------- Various -----------------------------------

action.destructive_requires_name: true //是否禁用全局通配符操作

action.auto_create_index: false //是否自动创建索引

xpack.security.enabled: false //是否启用安全认证

#---------------------------------- Indices -----------------------------------

indices.fielddata.cache.size: 30%

indices.query.bool.max_clause_count: 100000

index.number_of_shards: 5

index.number_of_replicas: 5

index.translog.sync_interval: 30s

# 三、版本升级（Rolling upgrade）
    Rolling upgrade的备份过程可以让用户在一个时间内只升级集群中的某一个特定的节点。由于Elasticsearch集群具有非常优秀的容灾机制，因此，在删除集群中的某一个节点时，数据并不会丢失，而是可以由其余节点上的拷贝恢复。不建议在一个集群中长时间的运行多个版本的Elasticsearch实例，因为当删除的节点恢复时，将来自多个版本实例的数据汇聚到同一个节点会有可能会导致节点无法工作。

1.关闭shard 的实时分配选项，这样做的目的在于当集群shutdown之后可以快速的启动。这个参数默认是开启的，默认情况下当实例启动时，会尝试从其他节点实例上拷贝相关的shard副本至本地，这样会浪费大量的时间和耗费高额的IO资源。如果实时分配选项关闭了，那么当新的实例启动，尝试加入集群的时候，它不会从其他实例上拷贝shard副本。当实例完全启动之后，则应该再将该选项开启，以提供长期的容灾。

curl -XPUT localhost:9200/_cluster/settings -d ‘{
                "transient" : {
                    "cluster.routing.allocation.enable" : "none"
                }
        }‘

2.关闭所要升级版本的节点实例，并将其移除集群

curl -XPOST ‘http://localhost:9200/_cluster/nodes/_local/_shutdown‘

3.移除节点之后，等待剩余节点数据转移完成，直到确定所有的shard都被正确地分配

4.升级节点的Elasticsearch版本，最简单和最安全的办法就是下载一个全新的Elasticsearch版本到本地，并将原来Elasticsearch的配置文件复制到新的版本中，最好能建立一个Elasticsearch的软连接到最新版本文件所在的目录，这样可以方便将来使用

5.启动已经升级好的节点ES实例，并检查其是否正确地加入到集群中

6.重新开启shard reallocation选项（实时分配选项）

curl -XPUT localhost:9200/_cluster/settings -d ‘{
                "transient" : {
                    "cluster.routing.allocation.enable" : "all"
                }
        }‘

# 四、Docker使用
1. 版本
```
docker pull docker.elastic.co/elasticsearch/elasticsearch:5.6.16
docker pull docker.elastic.co/elasticsearch/elasticsearch:6.8.6
docker pull docker.elastic.co/elasticsearch/elasticsearch:7.5.1
```


