# 一、概念
## 1.缓存穿透

当有大量的请求，key 值根本不在 Redis 中，那么查询就会落到数据库上，这些请求就仿佛“穿透”过了 Redis 落在了数据库上，最后会导致数据库不堪重负直至崩溃。

**解决方案**:
- 将无效Key保存到Redis
- 布隆过滤器(不存在一定不存在，key存在很大可能存在[误判])-->Guava BloomFilter

## 2.缓存雪崩

通常我们在使用 Redis 的时候，都会为缓存设置过期时间，但是如果在某个时间点，有大量缓存失效，那么下一个时间点就会有大量请求访问到数据库，这种情况下，数据库可能因为访问量多大导致“崩溃”，这就是缓存雪崩

**解决方案**:
- 不设置过期时间
- 设置随机过期时间
- 使用互斥锁
- 双缓存（一级缓存[过期短]、二级缓存[过期长或不过期]）

# 二、安装部署
### 1. 下载解压
### 2. 启动
redis-server --service-install redis.windows-service.conf --loglevel verbose
#### 1）docker下集群
##### - 构建配置
```vim
rm -rf /opt/deploy/data/redis && mkdir -p /opt/deploy/data/redis && cd /opt/deploy/data/redis
vim redis-cluster.tmpl

port ${PORT}
protected-mode no
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 10000
cluster-slave-validity-factor 5
#cluster-announce-ip 172.21.32.85
cluster-announce-port ${PORT}
cluster-announce-bus-port 1${PORT}
cluster-require-full-coverage no
#cluster-allow-reads-when-down yes
appendonly yes
tcp-keepalive 300
timeout 30
repl-ping-slave-period 60
hz 1
repl-timeout 60

for port in `seq 6379 10 6389`; do \
  mkdir -p ./${port}/conf \
  && PORT=${port} envsubst < ./redis-cluster.tmpl > ./${port}/conf/redis.conf \
  && mkdir -p ./${port}/data; \
done

for port in `seq 6379 10 6389`; do \
  docker run -d -ti -p ${port}:${port} -p 1${port}:1${port} \
  -v /opt/deploy/data/redis/${port}/conf/redis.conf:/usr/local/etc/redis/redis.conf:rw \
  -v /opt/deploy/data/redis/${port}/data:/data:rw \
  --label com.docker.stack.namespace=redis-cluster \
  --restart always --name redis-${port} \
  --sysctl net.core.somaxconn=1024  \
  172.21.32.102:5000/redis:5.0.7-alpine redis-server /usr/local/etc/redis/redis.conf; \
done
```
##### - 组建集群
```
redis-cli --cluster create 172.21.32.36:6379 172.21.32.36:6389 172.21.32.37:6379 172.21.32.37:6389 172.21.32.38:6379 172.21.32.38:6389 --cluster-replicas 1

```
##### - 添加集群节点
```
#添加主节点(将172.21.32.36:6379加入172.21.32.37:6379集群中)
redis-cli --cluster add-node 172.21.32.36:6379 172.21.32.37:6379 
#添加从节点(将172.21.32.36:6389加入172.21.32.37:6379集群中)
redis-cli --cluster add-node 172.21.32.36:6389 172.21.32.37:6379  --cluster-slave --cluster-master-id 117457eab5071954faab5e81c3170600d5192270
#删除节点
redis-cli --cluster del-node 172.21.32.36:6389 f6a6957421b80409106cb36be3c7ba41f3b603ff
```
##### - 修复集群节点
```
redis-cli --cluster fix 172.21.32.36:6379  --cluster-search-multiple-owners
```
##### - 查看集群状态
```
redis-cli -p 6379 cluster nodes
或
redis-cli --cluster info 172.21.32.37:6379
```
# 三、性能优化
```conf
tcp-keepalive 300
timeout 30
repl-ping-slave-period 60
hz 1
repl-timeout 60
rdbchecksum  no
dbfilename dump.rdb
save 900 1
save 300 10
save 60 10000
appendonly no
appendfilename dump.aof
appendfsync no
no-appendfsync-on-rewrite no
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 256mb
```
# 四、命令
### 1.性能测试
```bash
redis-benchmark -h 127.0.0.1 -p 6379 -c 1000 -n 10000 -d 1024000  -q
```
> -c：并发量 -n 请求数，-d 数据大小字节 -q 退出
参考地址：http://www.runoob.com/redis/redis-benchmarks.html
