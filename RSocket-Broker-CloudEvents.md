Alibaba RSocket Broker采用CloudEvents数据格式对所有接入的应用进行事件通知，如配置推送、集群变更、应用上下线和自定义事件通知等。

目前广播主要是Broker多所有接入的应用进行广播，包含以下几种模式：

* 一对一定点推送: 给特定的应用实例发送事件，如在做变更测试等
* 一对广播: 主要是通知某一应用的所有实例，如某一应用配置发生变化，你可以使用该接口进行配置推送
* 全体广播: 给接入的所有应用实例发送事件广播，如broker集群变更等。

对应的Java接口如下: 

```java
public interface BroadcastSpread {

    Mono<Void> send(String appUUID, final CloudEventImpl cloudEvent);

    Mono<Void> broadcast(String appName, final CloudEventImpl cloudEvent);

    Mono<Void> broadcastAll(CloudEventImpl cloudEvent);

    default CloudEventImpl<Map<String, Object>> buildMapCloudEvent(@NotNull String type, @NotNull String subject, @NotNull Map<String, Object> data) {
        return CloudEventBuilder.<Map<String, Object>>builder()
                .withId(UUID.randomUUID().toString())
                .withSource(URI.create("broker://" + RSocketAppContext.ID))
                .withType(type)
                .withTime(ZonedDateTime.now())
                .withDataContentType("application/json")
                .withData(data)
                .withSubject(subject)
                .build();
    }
}
```

考虑到方便应用接入端的统一处理，目前CloudEvents只支持JSON格式，你可以使用基于Map的CloudEvent或者你自己构建的事件对象，这个都是支持的。

### 应用端如何接入事件消费
所有的CloudEvents事件都由"reactiveCloudEventProcessor"Spring Bean管理，你只需要订阅这个TopicProcessor，然后基于事件类型进行逻辑处理即可。

```java
@Component
public class XxxxCloudEventProcessor {

    @Autowired
    @Qualifier("reactiveCloudEventProcessor")
    private TopicProcessor<CloudEventImpl> eventProcessor;
    
    public void init() {
        eventProcessor.subscribe(cloudEvent -> {
            String type = cloudEvent.getAttributes().getType();
        });
    }
}    
```
