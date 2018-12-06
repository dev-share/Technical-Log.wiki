```bash
canal_destination=`sed '/canal.destination/!d;s/.*=//' $base/conf/example.properties | tr -d '\r'`
canal_destination=`sed '/canal.destination/!d;s/canal.destination=//' $base/conf/example.properties | tr -d '\r'`
server_ip=`ifconfig -a|grep inet|grep -v 127.0.0.1|grep -v inet6|awk '${print $2}'|tr -d "addr:"`

sed -i "s#^canal.destination=.*#canal.destination=$(echo $canal_destination)#g" conf/example.properties
sed -i 's/\r//' conf/*.properties
sed -i '1,2d' conf/example.properties
```