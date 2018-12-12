1. Spring的Schema相关参数查询
- 包含jar：spring-context-x.x.x.RELEASE.jar
- 位置：org.springframework.context.config
- 文件：spring-context-x.x.xsd

2.Spring的@Value高级用法
```java
 @Value("#{${thread.count}>0?${thread.count}:T(java.lang.Runtime).getRuntime().availableProcessors()*2}")
private int thread_count;
```