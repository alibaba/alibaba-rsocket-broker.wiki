在实际的项目开发中，我们需要编写对应的单元测试，如果这些测试并不涉及到和RSocket Broker之间的通讯，我们通常会系统应用不要去连接RSocket Broker，
这个时候我们通常会希望不要去连接对应的RSocket Broker，这样可以保证测试的速度，另外我们也不需要为测试准备特定的RSocket Broker服务器。
这个时候你只需要添加`rsocket.disabled=true`这一配置项即可。 你可以在`src/test/resources/application.properties`文件中添加，也可以如以下代码：

```java
@SpringBootTest
@TestPropertySource(properties = {"rsocket.disabled=true"})
public abstract class SpringBootBaseTest {
}
```

还有一种情况就是，你的应用中的一些服务是要访问RSocket Broker的，或者第三方开发包或spring-boot-starter有对RSocket Broker引用初始化对应的服务Bean，
这个时候我们需要初始化一个UpstreamManager，因为所有和RSocket Broker通讯的服务bean都是基于UpstreamManager进行初始化的，这样一个MockBean就可以完成RSocket Broker的模拟，代码如下：

```java
@SpringBootTest
@Import(SpringBootBaseTest.RSocketTestConfig.class)
@TestPropertySource(properties = {"rsocket.disabled=true"})
public abstract class SpringBootBaseTest {

    @TestConfiguration
    static class RSocketTestConfig {

        @Bean
        public UpstreamManager upstreamManager() {
            return new UpstreamManagerMock();
        }
    }
}
```

通过以上两种方式，你就可以在集成RSocket Broker的应用进行对应的单元测试和集成测试。