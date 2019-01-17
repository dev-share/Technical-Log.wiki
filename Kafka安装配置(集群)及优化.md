# 一.安装配置
1. 下载压缩包(例如：kafka_2.11-0.9.0.1.tgz)
2. 解压
```bash
tar -zvxf kafka_2.11-0.9.0.1.tgz -C /home/kafka
```
3. 配置(config/server.properties)
```properties
#唯一标识，集群时每个节点ID唯一，由Zookeeper负责集群工作
broker.id=0
#socket监听IP及端口(必须包含IP以便外网访问)
listeners=PLAINTEXT://192.168.0.1:9092
advertised.listeners=PLAINTEXT://192.168.0.1:9092
advertised.host.name=192.168.0.1
#Zookeeper负责记录topic位置以及集群工作
zookeeper.connect=localhost:2181
```
4.启动
```bash
bin/kafka-server-start.sh config/server.properties &
bin/kafka-server-start.sh config/server.properties --daemon
```
5.重启
- Linux重启脚本kafka-restart.sh
```bash
#!/bin/bash
path="${BASH_SOURCE-$0}"
path="$(dirname "${path}")"
path="$(cd "${path}";pwd)"
base=${path}/..
base_path="$(cd "${base}";pwd)"
echo "---------------${base_path}"
cd ${base_path}/bin
sh kafka-server-stop.sh
sh kafka-server-start.sh ${base_path}/config/server.properties &
```
- windows重启脚本kafka-restart.bat
```bat
@echo off
set base_path=%~dp0../..
@echo kafka-server-stop.bat
kafka-server-start.bat %base_path%/config/server.properties
```
# 二.性能优化
## 1.服务器优化(config/server.properties)
```properties
#核数为n，其值为:n+1
num.network.threads=5
#核数为n，其值为:2n
num.io.threads=8
#速率:100MB/s
socket.send.buffer.bytes=104857600
socket.receive.buffer.bytes=104857600
socket.request.max.bytes=104857600
replica.fetch.max.bytes=104857600
quota.producer.default=104857600
quota.consumer.default=104857600

#message.max.bytes=1000000 [default:1MB]
#log.segment.bytes=1073741824 [default:1GB]
```
## 2.Kafka生产者参数优化(productor.properties)
```properties
batch.size=1048576
linger.ms=100
acks=all
retries=2147483647
max.block.ms=9223372036854775807
request.timeout.ms=30000
```
# 三.kafka常用命令
## 1.查看所有topic
```bash
bin/kafka-topics.sh --list --zookeeper 192.168.1.110:2181
```
## 2.查看指定topic 下面的数据
```bash
bin/kafka-console-consumer.sh --bootstrap-server 192.168.1.117:9092  --from-beginning --topic example_t
```

> 其他命令参考：http://kafka.apache.org/quickstart