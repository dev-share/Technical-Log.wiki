# 一、安装部署
# 二、性能优化
# 三、命令
### 1.性能测试
```bash
redis-benchmark -h 127.0.0.1 -p 6379 -c 1000 -n 10000 -d 1024000  -q
```
> -c：并发量 -n 请求数，-d 数据大小字节 -q 退出
参考地址：http://www.runoob.com/redis/redis-benchmarks.html