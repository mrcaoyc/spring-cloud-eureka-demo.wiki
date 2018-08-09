引入相关依赖包,这里处理需要引入eureka相关的包，还需要引用openfeign以便远程调用
```
plugins {
    id 'java'
    id 'idea'
    id 'maven'
    id 'org.springframework.boot' version '2.0.0.RELEASE'
    id 'io.spring.dependency-management' version '1.0.6.RELEASE'
}
group 'com.examlple'
version '1.0-SNAPSHOT'

sourceCompatibility = 1.8

repositories {
    mavenCentral()
    mavenLocal()
}

dependencyManagement {
    imports {
        mavenBom 'org.springframework.cloud:spring-cloud-dependencies:Finchley.SR1'
    }
}

dependencies {
    compile 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
    compile 'org.springframework.cloud:spring-cloud-starter-openfeign'
    compile 'org.springframework.boot:spring-boot-starter-web'
    compile 'org.projectlombok:lombok:1.18.2'
}


task release(type: Copy) {
    from 'build/libs/user-service-1.0-SNAPSHOT.jar'
    into 'D:\\eureka'
}

release.dependsOn bootJar
```


添加一个UserClient，用来调用user-service服务中提供的API

```
package com.example.client;

import com.example.model.User;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;

/**
 * @author CaoYongCheng
 */
@FeignClient(name = "user-service")
public interface UserClient {
    @RequestMapping("/users/{userId}")
    User getUser(@PathVariable("userId") Integer userId);
}

```


添加HelloController用来显示当前指定ID的用户名

```
@RestController
public class HelloController {

    @Autowired
    private UserClient userClient;

    @GetMapping("/hello/{userId}")
    public String showMsg(@PathVariable("userId") int userId) {
        User user = userClient.getUser(userId);
        return "欢迎您：{"+user.getName()+"}";
    }
}

```


配置bootstrap.yml
```
spring:
  application:
    name: hello-service
eureka:
  client:
    register-with-eureka: false
    service-url:
      defaultZone: http://localhost:20001/eureka/ , http://localhost:20002/eureka/
server:
  port: 20031
```



通过访问地址http://localhost:20031/hello/2
![image](https://note.youdao.com/yws/public/resource/e63c5e551878f84b2811d0b9d725d554/xmlnote/70C16C02DC734F20B805BD497CD3739B/14915)


