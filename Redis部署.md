## 一、集群
1. docker下
```vim
rm -rf /opt/deploy/data/redis && mkdir -p /opt/deploy/data/redis && cd /opt/deploy/data/redis
vim redis-cluster.tmpl

port ${PORT}
protected-mode no
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
cluster-announce-ip 172.21.32.61
cluster-announce-port ${PORT}
cluster-announce-bus-port 1${PORT}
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
  --sysctl net.core.somaxconn=1024 172.21.32.102:5000/redis:5.0.7-alpine redis-server /usr/local/etc/redis/redis.conf; \
done

redis-cli --cluster create 172.21.32.58:6379 172.21.32.58:6389 172.21.32.59:6379 172.21.32.59:6389 172.21.32.61:6379 172.21.32.61:6389 --cluster-replicas 1

```

2. 配置优化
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