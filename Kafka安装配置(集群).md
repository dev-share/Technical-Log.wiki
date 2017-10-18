1.下载压缩包(例如：kafka_2.11-0.9.0.1.tgz)

2.解压

tar -zvxf kafka_2.11-0.9.0.1.tgz -C /home/kafka

3.配置(config/server.properties)

#唯一标识，集群时每个节点ID唯一，由Zookeeper负责集群工作

broker.id=0

# socket监听IP及端口(必须包含IP以便外网访问)

listeners=PLAINTEXT://192.168.0.1:9092

#Zookeeper负责记录topic位置以及集群工作

zookeeper.connect=localhost:2181