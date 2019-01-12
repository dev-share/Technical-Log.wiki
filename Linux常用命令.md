## 一、shell脚本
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
#### 5. shell脚本格式化问题
```bash
cd /home/xxx/bin
dos2unix *
```
或
```
vim test.sh
:set fileformat=unix
:wq!
```
> 解决问题：syntax error unexpected end of file

## 一、性能监控
#### 1. 用户使用率
```bash
sar -u 1 3
```
#### 2. 网络传输
```bash
sar -n DEV 1 3
```
#### 3. 磁盘IO
```bash
iostat -xz 1
```
#### 4. CPU占用情况
```bash
mpstat -P ALL 1 3
```
#### 5. 内存使用情况
```bash
free -h
```
#### 6. 系统负载情况
```bash
top
### 带c键查看更多
```
#### 7. 硬盘使用情况
```bash
df -h
```
#### 8. 硬盘文件夹使用情况
```bash
du -h --max-depth=2 /home
```
#### 9. 查看网卡网口名称
```bash
ifconfig
#查看对于IP前的网口名称，如：eth1、p4p1
```
#### 10. 查看网口带宽
```bash
ethtool p4p1
#带宽参数Speed: 10000Mb/s == 1250 MB/s
Settings for p4p1:
	Supported ports: [ FIBRE ]
	Supported link modes:   1000baseT/Full 
	                        10000baseT/Full 
	Supported pause frame use: Symmetric Receive-only
	Supports auto-negotiation: No
	Advertised link modes:  10000baseT/Full 
	Advertised pause frame use: No
	Advertised auto-negotiation: No
	Speed: 10000Mb/s
	Duplex: Full
	Port: FIBRE
	PHYAD: 1
	Transceiver: internal
	Auto-negotiation: off
	Supports Wake-on: g
	Wake-on: d
	Current message level: 0x00000000 (0)

```
#### 11. 查看内存占用前10条情况
```bash
ps aux|head -1;ps aux --width 200|sort -rn -k +4|head
```
#### 12. 查看CPU占用前10条情况
```bash
ps aux|head -1;ps aux --width 200|sort -rn -k +3|head
```
## 三、命令
#### 1. 查杀进程
```bash
kill -9 `ps -ef|grep BackendMain|grep -v grep|awk '{print $2}'`
```
#### 2. 查java进程
```bash
jps -m -v
```
#### 3. 防火墙
```bash
iptables -A INPUT -p tcp -d 10.10.1.189 --dport 24999 -j ACCEPT
iptables -A OUTPUT -p tcp -d 10.10.1.189 --sport 24999 -j ACCEPT
iptables -L -n --line-number
iptables -D INPUT 1
iptables -D OUTPUT 1
```
> 及时开启指定端口 /etc/sysconfig/iptables

```bash
#重启iptables 
service iptables save && service iptables restart
#关闭防火墙
chkconfig iptables off && service iptables stop
#
/etc/init.d/iptables save 
/etc/init.d/iptables restart
/usr/sbin/iptables save
/usr/sbin/iptables restart
```