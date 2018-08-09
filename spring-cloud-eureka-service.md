#### 高可用注册中心
在微服务架构这样的分布式环境中，我们需要充分考虑发生故障的情况，所以在生产环境中必须对各主机进行高可用部署，对于微服务如此，对于服务中心也一样。前面我们使用的单节点的服务注册中心，这在生产环境中显然并不适合，我们需要构建高可用的服务注册中心以增强系统的可用性。    

Eureka Server的设计一开始就考虑了高可用问题，在Eureka的服务治理设计中，所有节点即使服务提供方，也是服务消费方，服务注册中心也不例外。是否还节的在单节点的配置，我们设置过下面这两个参数，让服务注册中心不在注册自己：

```
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
```

Eureka Server的高可用实际上就是将自己作为服务向其他服务中心注册自己，这样就可以形成一组互相注册的服务注册中心，已实现服务清单的互相同步，达到高可用的效果。下面我们构建一个双节点的服务注册中心集群。


#####  1. 引入依赖包

```
plugins{
    id 'java'
    id 'idea'
    id 'org.springframework.boot' version '2.0.0.RELEASE'
    id 'io.spring.dependency-management' version '1.0.6.RELEASE'
}

group 'com.example'
version '1.0-SNAPSHOT'
sourceCompatibility = 1.8

repositories {
    mavenCentral()
    mavenLocal()
}

dependencies {
    compile('org.springframework.cloud:spring-cloud-starter-netflix-eureka-server')
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:Finchley.SR1"
    }
}
```



##### 2.用用程序入口

```
@SpringBootApplication
@EnableEurekaServer
public class EurekaServiceApp {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServiceApp.class, args);
    }
}
```


##### 3.配置bootstrap.yml

bootstrap.yml   
配置一些公共内容
```
spring:
  profiles:
    active: service1
  application:
    name: eureka-server
```



bootstrap-service1.yml
```
server:
  port: 20001
eureka:
  instance:
    hostname: eureka-service1
  client:
    service-url:
      defaultZone: http://localhost:20002/eureka/
```


bootstrap-service2.yml
```
server:
  port: 20002
eureka:
  instance:
    hostname: eureka-service2
  client:
    service-url:
      defaultZone: http://localhost:20001/eureka/
```


eureka-service1注册到eureka-service2，将eureka-service2注册到eureka-service1




##### 运行jar

启动service1
```
java -jar spring-cloud-eureka-service-1.0-SNAPSHOT.jar --spring.profiles.active=service1
```

启动service2
```
java -jar spring-cloud-eureka-service-1.0-SNAPSHOT.jar --spring.profiles.active=service2
```



##### 查看结果

在localhost:20001中看到EUREKA-SERVER有两个可以节点

***![](https://note.youdao.com/yws/public/resource/e63c5e551878f84b2811d0b9d725d554/xmlnote/1E288F5697474AC6A9F0217690F77FCC/14777)

![image](https://note.youdao.com/yws/public/resource/e63c5e551878f84b2811d0b9d725d554/xmlnote/1E288F5697474AC6A9F0217690F77FCC/14777)

同理在localhost:20001也有两个       
![image](https://note.youdao.com/yws/public/resource/e63c5e551878f84b2811d0b9d725d554/xmlnote/E51DB27A52D946AEB974CAA048A75D12/14779)