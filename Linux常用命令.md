#### 1. 取配置文件属性值
```bash
canal_destination=`sed '/canal.destination/!d;s/.*=//' $base/conf/example.properties | tr -d '\r'`
canal_destination=`sed '/canal.destination/!d;s/canal.destination=//' $base/conf/example.properties | tr -d '\r'`
```
#### 2. 配置文件属性赋值
```bash
sed -i "s#^canal.destination=.*#canal.destination=$(echo $canal_destination)#g" conf/example.properties
sed -i 's/\r//' conf/*.properties
```
#### 3. 删除配置文件行
```bash
sed -i '1,2d' conf/example.properties
```
#### 4. 获取Linux服务IP
```bash
server_ip=`ifconfig -a|grep inet|grep -v 127.0.0.1|grep -v 0.0.0.0|grep -v inet6|awk '{print $2}'|tr -d "addr:"`
```