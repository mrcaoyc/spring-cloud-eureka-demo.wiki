
先构建一个SpringBoot API项目,引入相关依赖       

build.gradle
```
plugins {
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
    compile 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
    compile 'org.springframework.boot:spring-boot-starter-web'
    compile 'org.projectlombok:lombok:1.18.2'
}

dependencyManagement {
    imports {
        mavenBom 'org.springframework.cloud:spring-cloud-dependencies:Finchley.SR1'
    }
}
```

提供一个User服务

```
@RestController
@Slf4j
public class UserController {

    private List<User> users;

    @Autowired
    private Environment environment;

    public UserController() {
        users = new ArrayList<>();
        users.add(new User(1, "小王"));
        users.add(new User(2, "小李"));
        users.add(new User(3, "小张"));
    }

    @GetMapping("/users/{userId}")
    public HttpEntity<?> getUser(@PathVariable("userId") Integer userId) {
        log.info("UserService 端口 {} ", environment.getProperty("server.port"));
        Optional<User> optionalUser = users.stream().filter(user -> Objects.equals(user.getId(), userId)).findFirst();
        return optionalUser.map(user -> new ResponseEntity<>(user, HttpStatus.OK))
                .orElseGet(() -> new ResponseEntity<>(HttpStatus.NOT_FOUND));
    }
}
```

启用Eureka发现服务

```
@SpringBootApplication
@EnableEurekaClient
public class ServiceApplication1 {
    public static void main(String[] args) {
        SpringApplication.run(ServiceApplication1.class, args);
    }
}
```


配置bootstrap.yml

```
spring:
  application:
    name: user-service
  profiles:
    active: service1
eureka:
  client:
    service-url:
      defaultZone: http://localhost:20001/eureka/ , http://localhost:20002/eureka/
```

bootstrap-service1.yml

```
server:
  port: 20011
```

bootstrap-service2.yml

```
server:
  port: 20012
```

分别启动两个服务
```
java -jar user-service-1.0-SNAPSHOT.jar --spring.profiles.active=service1
java -jar user-service-1.0-SNAPSHOT.jar --spring.profiles.active=service2
```


然后在两个注册中心中可以看到，有个user-service服务，并且有两个节点
![image](https://note.youdao.com/yws/public/resource/e63c5e551878f84b2811d0b9d725d554/xmlnote/F40D228CA99F451EBAB97B1824DFDCEF/14886)

