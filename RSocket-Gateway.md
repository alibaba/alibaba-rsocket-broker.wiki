RSocket Gateway是指将其他通讯协议适配到RSocket上，从而可以消费RSocket Service。 目前主要包括以下一些适配:

* HTTP Gateway(内置): 通过HTTP协议访问RSocket服务
* gRPC: 以gRPC接口访问RSocket服务
* MQTT: 以MQTT协议访问RSocket服务


### RSocket HTTP Gateway

Alibaba RSocket Broker默认提供对HTTP访问的支持，相信请访问： https://github.com/alibaba/alibaba-rsocket-broker/tree/master/alibaba-broker-http-gateway

### RSocket gRPC Gateway

* Reactive gRPC: Reactive stubs for gRPC, 将gRPC的接口转换为Reactive方式，更方便和RSocket服务集成 https://github.com/salesforce/reactive-grpc
* Spring Boot starter module for gRPC framework: 快速发布你的gRPC服务 https://github.com/LogNet/grpc-spring-boot-starter


### RSocket MQTT Gateway

基于Netty的MQTT的Encoder和Decoder，建立MQTT和RSocket通讯的桥梁，主要是基于RSocket的Request/Stream模型。


