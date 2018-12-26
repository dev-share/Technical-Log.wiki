## 一、Spring上下文
1. Spring的Schema相关参数查询
- 包含jar：spring-context-x.x.x.RELEASE.jar
- 位置：org.springframework.context.config
- 文件：spring-context-x.x.xsd

## 二、Spring EL
1.Spring的填充普通类
```java
 @Value("#{${thread.count}>0?${thread.count}:T(java.lang.Runtime).getRuntime().availableProcessors()*2}")
private int thread_count;
```
2.Spring的填充Bean
```java
AckMode MANUAL = org.springframework.kafka.listener.AbstractMessageListenerContainer.AckMode.MANUAL
AckMode BATCH = org.springframework.kafka.listener.AbstractMessageListenerContainer.AckMode.BATCH
@Value("#{${enable.auto.commit}?@BATCH:@MANUAL}")
private AckMode ackMode;
```
3.Spring的填充Class
```java
AckMode MANUAL = org.springframework.kafka.listener.AbstractMessageListenerContainer.AckMode.MANUAL
AckMode BATCH = org.springframework.kafka.listener.AbstractMessageListenerContainer.AckMode.BATCH
@Value("#{${enable.auto.commit}?B(BATCH):B(MANUAL)}")
private AckMode ackMode;
```

## 二、Spring xml配置
1.Spring的枚举
```xml
<bean id="BATCH" class="org.springframework.beans.factory.config.FieldRetrievingFactoryBean">
		<property name="staticField" value="org.springframework.kafka.listener.AbstractMessageListenerContainer.AckMode.BATCH"/>
</bean>
```
2.Spring方法构造bean
```xml
<bean id="kafkaProducerListener" class="com.kafka.spring.KafkaProducerService" autowire-candidate="false"/>
<bean id="producerListener" factory-bean="kafkaProducerListener" factory-method="callback"/>
```
> autowire-candidate="false" 不产生bean，防止同一类产生多个bean