# Spring-boot CLI

## Spring-boot CLI 소개
* 스프링을 이용해 빠르게 간편하게 프로토타이핑을 만들어 볼 수 있게 도와주는 커맨드라인 툴
	* [spring-boot-cli/samples/](https://github.com/spring-projects/spring-boot/tree/v2.2.5.RELEASE/spring-boot-project/spring-boot-cli/samples) 페이지에서 다양한 예제를 만나볼 수 있음
* **Groovy 스크립트**으로만 프로그래밍  가능
* 자바 1.6버전 이상의 필요
* zsh/bash 자동완성 기능지원

### 자동완성 활용예

```
$ spring <TAB>
encodepassword  -- Encode a password for use with Spring Security
grab            -- Download a spring groovy script's dependencies to ./repository
help            -- Get help on commands
init            -- Initialize a new project using Spring Initializr (start.spring.io)
install         -- Install dependencies to the lib/ext directory
jar             -- Create a self-contained executable jar file from a Spring Groovy script
run             -- Run a spring groovy script
shell           -- Start a nested shell
uninstall       -- Uninstall dependencies from the lib/ext directory
version         -- Show the version
war             -- Create a self-contained executable war file from a Spring Groovy script
```

## Spring-boot CLI 설치 
```
$ brew update
$ brew tap pivotal/tap
$ brew install springboot
```
* *macOS만 기재해뒀는데 Windows 설치는 [JournalDev 블로그](https://www.journaldev.com/8195/spring-boot-cli-setup-and-helloworld-example) 에 친절히 설명되어 있음*

## Spring-boot CLI 활용예

### BCrypt 암호화 
```
$ spring encodepassword "helloworld"
{bcrypt}$2a$10$4tdL/kPzseCki6gj.i9CSe6Azyg7xE3oKqTucjbf5dy6xLS2uTWb6
```

### Web

#### hello.groovy
```
@RestController
class WebApplication {

    @RequestMapping("/")
    String home() {
        "Hello World!"
    }

}
```

#### Web 애플리케이션 실행
```
$ spring run hello.groovy
WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by org.codehaus.groovy.vmplugin.v7.Java7$1 (jar:file:/usr/local/Cellar/springboot/2.2.1.RELEASE/lib/spring-boot-cli-2.2.1.RELEASE.jar!/BOOT-INF/lib/groovy-2.5.8.jar!/) to constructor java.lang.invoke.MethodHandles$Lookup(java.lang.Class,int)
WARNING: Please consider reporting this to the maintainers of org.codehaus.groovy.vmplugin.v7.Java7$1
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
WARNING: All illegal access operations will be denied in a future release

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.2.1.RELEASE)

2020-03-06 23:33:18.239  INFO 65352 --- [       runner-0] o.s.boot.SpringApplication               : Starting application on 01L0217075471DD with PID 65352 (started by daekwon.kang in /Users/daekwon.kang/Code/mine/temp)
2020-03-06 23:33:18.248  INFO 65352 --- [       runner-0] o.s.boot.SpringApplication               : No active profile set, falling back to default profiles: default
2020-03-06 23:33:19.271  INFO 65352 --- [       runner-0] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2020-03-06 23:33:19.290  INFO 65352 --- [       runner-0] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2020-03-06 23:33:19.290  INFO 65352 --- [       runner-0] org.apache.catalina.core.StandardEngine  : Starting Servlet engine: [Apache Tomcat/9.0.27]
2020-03-06 23:33:19.341  INFO 65352 --- [       runner-0] org.apache.catalina.loader.WebappLoader  : Unknown class loader [org.springframework.boot.cli.compiler.ExtendedGroovyClassLoader$DefaultScopeParentClassLoader@1bc6a36e] of class [class org.springframework.boot.cli.compiler.ExtendedGroovyClassLoader$DefaultScopeParentClassLoader]
2020-03-06 23:33:19.388  INFO 65352 --- [       runner-0] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2020-03-06 23:33:19.388  INFO 65352 --- [       runner-0] o.s.web.context.ContextLoader            : Root WebApplicationContext: initialization completed in 976 ms
2020-03-06 23:33:19.577  INFO 65352 --- [       runner-0] o.s.s.concurrent.ThreadPoolTaskExecutor  : Initializing ExecutorService 'applicationTaskExecutor'
2020-03-06 23:33:19.942  INFO 65352 --- [       runner-0] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
2020-03-06 23:33:19.946  INFO 65352 --- [       runner-0] o.s.boot.SpringApplication               : Started application in 2.358 seconds (JVM running for 4.514)
2020-03-06 23:34:00.558  INFO 65352 --- [nio-8080-exec-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2020-03-06 23:34:00.558  INFO 65352 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2020-03-06 23:34:00.570  INFO 65352 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 12 ms
```

#### Web 애플리케이션 테스트
```
$ curl localhost:8080
Hello World!
```

## Reference
* https://docs.spring.io/spring-boot/docs/current/reference/html/spring-boot-cli.html
* [Spring Boot CLI 맥 환경에 설치하기](http://theeye.pe.kr/archives/1985)
* [spring-boot-cli/samples/](https://github.com/spring-projects/spring-boot/tree/v2.2.5.RELEASE/spring-boot-project/spring-boot-cli/samples)