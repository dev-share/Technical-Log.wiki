Welcome to the complex-system wiki!

# 一、Java常见问题
1. Java8 lambda 使用Collectors.toMap方法时的两个问题： 
- 1)当key重复时，会抛出异常：java.lang.IllegalStateException: Duplicate key **
- 2)当value为null时，会抛出异常：java.lang.NullPointerException
> 以下两种解决方式
```java
List<RealtimeTag> tags;
tagValues  = tags.stream().filter(tag->StringUtils.isNotBlank(tag.getTag())&&Objects.nonNull(tag.getValue())).collect(Collectors.toMap(RealtimeTag::getTag, RealtimeTag::getValue,(v1,v2)->v2));							
```
```
List<RealtimeTag> tags;
tagValues  = tags.stream().collect(Collector.of(HashMap::new, (m,tag)->m.put(tag.getTag(),tag.getValue()), (v1,v2)->v2, Characteristics.IDENTITY_FINISH));
```

>_以上均属自主研发,版权归个人所属_