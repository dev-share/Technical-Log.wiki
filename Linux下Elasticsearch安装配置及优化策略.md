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

4.性能优化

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
 
 # ---------------------------------- Cluster -----------------------------------

 cluster.name: elasticsearch

# ------------------------------------ Node ------------------------------------

 node.name: elasticsearch-node1

# ----------------------------------- Paths ------------------------------------

# ----------------------------------- Memory -----------------------------------

bootstrap.memory_lock: true

bootstrap.system_call_filter:false

# ---------------------------------- Network -----------------------------------

# network.host: 192.168.0.1

 http.port: 9200

http.compression: true

transport.tcp.port: 9300

transport.tcp.compress: true

# --------------------------------- Discovery ----------------------------------

#discovery.zen.minimum_master_nodes: 3

 discovery.zen.ping_timeout: 10s 

 discovery.zen.fd.ping_retries: 3 

 discovery.zen.fd.ping_interval: 3s 

 discovery.zen.fd.ping_timeout: 30s

# ---------------------------------- Gateway -----------------------------------

# gateway.recover_after_nodes: 3

# ---------------------------------- Various -----------------------------------

action.destructive_requires_name: true //是否禁用全局通配符操作

action.auto_create_index: false //是否自动创建索引

xpack.security.enabled: false //是否启用安全认证

# ---------------------------------- Indices -----------------------------------

indices.fielddata.cache.size: 30%

indices.query.bool.max_clause_count: 100000

index.number_of_shards: 5

index.number_of_replicas: 5

index.translog.sync_interval: 30s
