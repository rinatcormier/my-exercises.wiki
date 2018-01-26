## Basic Security
In order to switch on basic security in Spring Boot Application you just need to include follow dependency:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```
In this case for authenticating Spring Boot uses default credentials:  
_user/{password generates automatically when application starts, see logs}_