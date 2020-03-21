Alibaba RSocket Broker可观测性，目前主要包括Metrics、Logging的支持。


### Prometheus支持
Alibaba RSocket Broker是基于Spring Boot的应用，默认集成了Micrometer的Prometheus模块，
我们可以通过 http://localhost:9997/actuator/prometheus 就可以访问Prometheus格式的metrics。

另外，我们只需要在Prometheus的配置项中添加rsocket broker对应的scrape_config，配置样例如下：

```yaml
scrape_configs:
  - job_name: 'alibaba-rsocket-broker'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 5s
    static_configs:
      - targets: ['broker_ip:9997']
```

如果你要采集各个应用的Metrics，你不需要让Prometheus去连接对应应用的REST API接口，有某些情况下，有可能Prometheus访问不到应用实例，如应用实例部署Edge端等。
你可以通过Broker提供的Metrics采集API来获取应用的Metrics信息，URL如下

```
curl http://localhost:9998/metrics/b739c100-9c4c-4eac-96fd-00821716fedb
```

更多关于Micrometer的Prometheus和Grafana集成，请参考Micrometer Prometheus文档 http://micrometer.io/docs/registry/prometheus

这里列举一下默认的一些metrics项：

* 基于service name的调用次数
* RSocket的四个通讯接口调用次数
* 连接到broker的应用数、服务接口数量、服务提供方数量
* broker集群的机器数

### 日志支持
Spring Boot支持使用logback或者log4j进行日志记录，不少日志系统也提供了对应的Logback、Log4j和Spring Boot的支持，大家可以自行参考日志系统对应的开发文档。  
这里列举一些接入案例供大家参考：

* 在spring boot中三分钟上手阿里云日志服务Log Service: https://neatlifecoco.com/15589619730811.html
* Logback JSON encoder and appenders: https://github.com/logstash/logstash-logback-encoder

关于Spring Boot的logging特性，请访问： [Spring Boot features logging](https://docs.spring.io/spring-boot/docs/2.2.4.RELEASE/reference/htmlsingle/#boot-features-logging)

### Tracing
RSocket在协议设计上，已经考虑到对Tracing的支持，可以参考 https://github.com/rsocket/rsocket/blob/master/Extensions/Tracing-Zipkin.md
Alibaba RSocket Broker也对添加了TracingMetadata，考虑到性能的一些问题，这一特性还没有被内置。 接下来我们会通过Adapter方式进行扩展。

目前的一些工作：

* Zipkin Server With RSocket Collector:  通过RSocket fireAndForget完成span的采集。目前的方案是Spring Boot 2.2.x + @EnableZipkinServer + Spring RSocket https://github.com/linux-china/zipkin-rsocket-server
* Zipkin Sender RSocket实现，这个并不是什么问题。 可能需要提供一个ZipkinService，这样任何应用都可以通过RSocket Broker完成span发送，而不用关注Zipkin Server在哪里。 https://github.com/linux-china/zipkin-sender-rsocket
* Brave对接代码完成 https://github.com/openzipkin/brave/tree/master/brave

希望通过这些调整能够将Tracing整合到Broker，同时不影响Broker的性能，于此同时Zipkin服务RSocket化，应用不用进行Zipkin相关的配置。

### 实现思路

* Responder Handler实现： 如果你现在就像实现Tracing的功能，我们建议在RSocketBrokerResponderHandler.java和RSocketResponderHandler.java中添加Tracing支持。

```
 ScopedSpan span = tracer.startScopedSpanWithParent("alibaba-rsocket-broker",parentSpan);
 return rsocket.requestResponse(payload)
                .doOnError((span::error))
                .doFinally((signalType -> span.finish()));
```

* RSocketInterceptor: 通过ResponderPlugin，拦截RSocket，解析TracingMetadata完成trace。

