## 1.shell脚本
```bash
JAVA_OPTS=" $JAVA_OPTS -Dcom.sun.management.jmxremote.port=9999 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -Djava.rmi.server.hostname=192.168.1.54"
```
> ##### java.rmi.server.hostname=IP改成服务器IP