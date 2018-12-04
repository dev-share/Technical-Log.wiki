### 滚动升级（Rolling upgrade）
Cluster Nodes : 192.168.0.100,192.168.0.101,192.168.0.102,192.168.0.103
1. 关闭分配(192.168.0.100)
```http
PUT _cluster/settings
{
  "transient": {
    "cluster.routing.allocation.enable": "none"
  }
}
```
2. 刷新同步(192.168.0.100)使数据激活平衡
```http
POST _flush/synced
```
3. 停止低版本节点(杀掉进程)
4. 升级版本
 - A. 将关闭的低版本配置文件(elasticsearch.yml)替换新版本配置文件
 - B. 安装插件
 - C. 启动新版本节点
5. 查看节点集群情况（新节点是否加入集群）
```http
GET _cat/nodes?v
```
6. 启用分配(192.168.0.100)
```http
PUT _cluster/settings
{
  "transient": {
    "cluster.routing.allocation.enable": "all"
  }
}
```
7. 刷新同步(192.168.0.100)使数据激活平衡
```http
POST _flush/synced
```
8. 等待节点恢复以及数据同步完成(yellow --> green)(192.168.0.100)
```http
GET _cat/health
```
9. 查看数据恢复情况
```http
GET _cat/recovery
```
10. 重复1-9步骤升级其他节点(192.168.0.101,192.168.0.102,192.168.0.103)