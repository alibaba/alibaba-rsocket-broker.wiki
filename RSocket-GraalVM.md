RSocket结合GraalVM实现应用的Native Image化，GraalVM native image化后，会让应用启动的更快，内存消耗更小。

# Spring Boot应用注意事项

* 将@SpringBootApplication的proxyBeanMethods属性设置为false

```java
@SpringBootApplication(proxyBeanMethods = false)
public class RsocketGraalApp {
    public static void main(String[] args) {
        SpringApplication.run(RsocketGraalApp.class, args);
    }
}
```

* RSocket通讯主要是基于interface通讯，这就不涉及到GraalVM Proxy的问题，详细的请参考： https://www.graalvm.org/reference-manual/native-image/BuildConfiguration/#assisted-configuration-of-native-image-builds

详细的Demo请参考： https://github.com/alibaba-rsocket-broker/rsocket-graal-demo