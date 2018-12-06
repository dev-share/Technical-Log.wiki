# 一.MySQL配置
1. 下载
[纯净版](http://ftp.ntu.edu.tw/MySQL/Downloads/MySQL-8.0/mysql-8.0.11-winx64.msi)
[完全版](https://cdn.mysql.com//Downloads/MySQLInstaller/mysql-installer-community-8.0.11.0.msi)
2. Windows安装/卸载
```cmd
"D:\MySQL8\bin\mysqld.exe" --install  MySQL8 --defaults-file="D:\MySQL8\my.ini"
"D:\MySQL8\bin\mysqld.exe" --remove  MySQL8
```
3. Windows安装
- 纯净版安装
  > 可以自定义路径
- 完全版安装
  > 自定义用户以及配置
- root登录（MySQL8）
  > alter user 'root'@'localhost' identified with mysql_native_password by 'root';
# 二.MySQL数据处理

1. MySQL远程导入导出
```sql
mysqldump --host=h1 -uroot -proot --databases db1 |mysql --host=h2 -uroot -proot db2

ex.
mysqldump --host=192.168.80.137 -uroot -proot -C --databases test |mysql --host=192.168.80.133 -uroot -proot test 
```
2. 服务器导出
```sql
mysqldump -uroot -proot --all-databases >/tmp/all.sql
mysqldump -uroot -proot --databases db1 db2 >/tmp/user.sql
mysqldump -uroot -proot --databases db1 --tables a1 a2  >/tmp/db1.sql
mysqldump -uroot -proot --databases db1 --tables a1 --where='id=1'  >/tmp/a1.sql
mysqldump -uroot -proot --no-create-info --databases db1 --tables a1 --where="id='a'"  >/tmp/a1.sql
mysqldump -uroot -proot --no-data --databases db1 >/tmp/db1.sql
```
```sql
mysqldump -uroot --add-drop-table db1>/home/user/db2.sql;
```
2. 服务器导入
```sql
use db2;
source /home/user/db2.sql;
```
参考:(http://www.cnblogs.com/chenmh/p/5300370.html)

3. 批量删除进程
```sql
select concat('KILL ',id,';') from information_schema.processlist  into outfile '/home/kill_sql.sql';
source /home/kill_sql.sql
```
# 三.MySQL常见
1. 查询表名
```sql
select table_name from information_schema.tables where table_schema='database1' and table_name not in('table1')
```

2. 定时器
```sql

delimiter $$
create event channel_test_event  
on schedule every 1 second starts timestamp '2018-12-06 18:00:10'
do
begin
    start transaction;
    set @timenow=now(); #开始事务

		INSERT INTO `channel_test` (`sp_id`, `product_type`, `channel_id`, `name`, `price`, `notice`, `source_segment`, `static_ext`, `support_cmcc`, `support_unicom`, `support_telecom`, `support_international`, `support_area`, `msg_index_type`, `mo_match_type`, `have_report`, `have_mo`, `size_max`, `size_first`, `size_charge`, `cover_key`, `submit_begin`, `submit_end`, `channel_status`, `baobei_model`, `sign_must_ext`, `allow_user_ext`, `auto_ext_src_prefix`, `auto_ext_src_length`, `save_model`, `pay_mode`, `limit_count`, `sent_count`, `charge_count`, `balance_alert_min`, `balance_alert_mails`, `balance_alert_mobiles`, `pause_count_min`) VALUES (1, 'sms', 130, concat('短信网关canal统计',NOW()), 3, '', '106942113', '', 'no', 'yes', 'no', 'no', '', 'multi', 'dest', 'yes', 'yes', 500, 70, 67, 0, '0000', '2400', 'normal', 'not_required', 'yes', 'no', '4', 2, 'single_thread', 'pre', 2521478, 0, 0, 100000, 'zhaoyu@spacei.com.cn  zhangling@spacei.com.cn  zhangfeini@spacei.com.cn', '15001210433 18710121898 13716794535  18311196021', 0);
    # update
    update channel_test set name=concat('update-短信网关canal统计',NOW()) where id<10000 and id>242;

    commit;  #提交事务
end  $$

#查看当前是否已开启事件调度器
#show variables like 'event_scheduler';
# drop index channel_id on channel_test;
#要想保证能够执行event事件，就必须保证定时器是开启状态，默认为关闭状态
#set global event_scheduler =1;或者set GLOBAL event_scheduler = ON;
#
# 停止
#ALTER EVENT channel_test_event DISABLE;
# 开启
#alter event channel_test_event enable;
# 查看状态
#select * from mysql.event

delimiter ;

```