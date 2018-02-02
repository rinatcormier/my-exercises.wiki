# Secure a Simple Spring MVC Application
## Basic Security
In order to switch on basic security in Spring Boot Application you just need to include follow dependency:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```
In this case for authenticating Spring Boot uses default credentials:  
```
user/{generates random password automatically when application starts, see logs}
```

If you want to change default credentials use next properties in _application.properties_ file:
```
security.user.name
security.user.password
```

In order to use authentication with login page it's need to add Java Config class with security configurations:
```
@EnableWebSecurity
public class LssSecurityConfig extends WebSecurityConfigurerAdapter {

    @Autowired
    public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception { // @formatter:off
        auth
            .inMemoryAuthentication()
            .withUser("user").password("pass").roles("USER");
    } // @formatter:on
}
```
In this way default login page defined implicitly.

**Important:** the general ```anyRequest()``` and the more specific ```.antMatchers("/delete/**")``` - _should be in the order: the more specific first, the more general last_.

**It'd be better to define a custom login action URL:**
```
.loginProcessingUrl("/doLogin")
```
The reason we don’t want to stick to the default is because the default exposes the fact that we’re using Spring Security (which is not ideal).

## Anonymous "Authentication"
The concept of "anonymous authentication" is often times a source of confusion. The underlying issue is that there is a lot of code that relies on an principal existing, and so - when we're in an unauthenticated context - that logic doesn't work.

A couple of quick example of such logic are logging and audit.

In those cases, instead of having to manually null checks and deal with this scenario manually - it's much easier to have an "anonymous" user to fall back on.

# A Full Registration Flow
[The Spring Security Registration series](http://www.baeldung.com/spring-security-registration)