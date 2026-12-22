# SpringBoot常见面试题
```java
SpringBoot 三大核心能力
├── ① 自动配置（AutoConfiguration）   ← 最常考
│     ├── @SpringBootApplication 三合一
│     ├── spring.factories / AutoConfiguration.imports
│     ├── 条件注解 @ConditionalOnXxx
│     └── @EnableAutoConfiguration 原理
├── ② starter 起步依赖                ← 依赖聚合
│     └── spring-boot-starter-web 等
├── ③ 内嵌容器                        ← 免部署 Tomcat
│     └── Tomcat/Jetty/Undertow
└── ④ 启动流程 + 生命周期

```

```java
@SpringBootApplication
= @SpringBootConfiguration   // 本质是 @Configuration，标记这是配置类
+ @EnableAutoConfiguration    // ⭐ 开启自动配置（核心）
+ @ComponentScan              // 扫描当前包及子包的 @Component

```

```java
启动类 @SpringBootApplication
        │
        ▼
@EnableAutoConfiguration
        │ 通过 @Import 引入
        ▼
AutoConfigurationImportSelector
        │
        ▼
① 读取 META-INF/spring.factories（Boot 2.7 及以前）
   或 META-INF/spring/...AutoConfiguration.imports（Boot 3.0+）
        │ 拿到一堆自动配置类全限定名
        ▼
② 去重、排除（@EnableAutoConfiguration(exclude=...)）
        │
        ▼
③ 条件过滤 @ConditionalOnXxx（按需装配，不是全装）
        │
        ▼
④ 把满足条件的配置类注册成 BeanDefinition，交给 IoC 容器
        │
        ▼
自动配置生效（如 DataSource、DispatcherServlet 自动就绪）

```



#### 问题1:SpringBoot内置的特殊的接口

> **自定义条件注解-**`**Condition**` **接口**

```java
// 1. 实现 Condition 接口
public class OnCustomSystemPropertyCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        // 检查环境变量或系统属性
        return "true".equals(System.getenv("ENABLE_CUSTOM_FEATURE"));
    }
}

// 2. 创建自定义注解
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Conditional(OnCustomSystemPropertyCondition.class) // 关联上面的条件
public @interface ConditionalOnCustomFeature {}

// 3. 使用
@Component
@ConditionalOnCustomFeature // 只有当环境变量 ENABLE_CUSTOM_FEATURE=true 时，这个 Bean 才会被创建
public class CustomFeatureService { ... }
```
---
> **全局异常处理接口-**`**@ControllerAdvice**`

```java
 // 这是 Spring Boot 最强大的“特定接口”之一，用于拦截所有 Controller 抛出的异常。
@RestControllerAdvice // = @ControllerAdvice + @ResponseBody
public class GlobalExceptionHandler {

    // 捕获特定的业务异常
    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusinessException(BusinessException e) {
        return Result.error(e.getMessage());
    }

    // 捕获参数校验异常 (JSR-303)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result<Map<String, String>> handleValidationExceptions(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error -> 
            errors.put(error.getField(), error.getDefaultMessage())
        );
        return Result.error("参数校验失败"); // 实际可返回 errors map
    }

    // 捕获所有未知异常
    @ExceptionHandler(Exception.class)
    public Result<Void> handleGeneralException(Exception e) {
        // 记录日志
        return Result.error("系统内部错误：" + e.getMessage());
    }
}
```
---

| 你的需求 | 推荐的“特定接口”方案 | 核心注解/类 |
| --- | --- | --- |
| 统一 API 返回格式 | 统一 DTO + 全局异常处理 | `@RestControllerAdvice`, `@ExceptionHandler` |
| 暴露业务监控数据 | Actuator 自定义端点 | `@Endpoint`, `@ReadOperation` |
| 接收外部回调/Webhook | 标准 Controller + 签名验证 | `@PostMapping`, `Filter` |
| 根据环境动态加载 Bean | 自定义条件注解 | `Condition`, `@Conditional` |
| 启动前修改配置 | 环境变量后处理器 | `EnvironmentPostProcessor` |
| 拦截特定 URL 做预处理 | 过滤器或拦截器 | `Filter`, `HandlerInterceptor` |

---

#### 问题2:SpringBoot自动装配的原理

```java
 // 核心注解 @SpringBootApplication 由3个注解组成
     // 1.@SpringBootConfiguration 标识为配置类
    // 2.@ComponentScan  扫描包下的Bean
    // 3.@EnableAutoConfiguration
       // SpringFactoriesLoader 扫描所有 Jar 包下的 META-INF/spring.factories（新版本为 org.springframework.boot.autoconfigure.AutoConfiguration.imports）文件，根据 Conditional 条件注解（如 @ConditionalOnClass）判断当前环境是否需要加载对应的配置类。

# 自动配置的关键入口
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.example.lib.MySmsAutoConfiguration,\
com.example.lib.MyRedisAutoConfiguration

# 其他扩展点（如监听器）
org.springframework.context.ApplicationListener=\
com.example.lib.MyListener
```
---

#### 问题3:在SpringBoot启动前 进行一些业务操作 需要用到SpringBoot的哪些特殊的接口来实现

```java
// 结论:ApplicationRunner 和 CommandLineRunner

// 这是 Spring Boot 专门提供的接口，设计初衷就是为了在应用启动完成后执行特定代码。它们是实现“启动后业务操作”的首选方案。

// ApplicationRunner接口特点
  // 1.接口简单，只有一个 run 方法。
  // 2.Spring 容器刷新完毕（所有 Bean 已创建）后自动调用。
  // 3.支持通过 @Order 注解控制多个 Runner 的执行顺序。
  // 4.CommandLineRunner 可以接收命令行参数，ApplicationRunner 接收封装后的参数对象（通常用这个更多）。

```
---
> **代码示例**

```java
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

@Component
@Order(1) // 定义执行顺序，数字越小越先执行
public class MyStartupTask implements ApplicationRunner {

    @Override
    public void run(ApplicationArguments args) throws Exception {
        System.out.println(">>> 正在执行启动后的业务逻辑：加载基础数据缓存...");
        // 在这里编写你的业务代码，例如：
        // 1. 从数据库加载字典表到 Redis
        // 2. 检查第三方服务连通性
        // 3. 发送钉钉/邮件通知“服务已启动”
    }
}
```
---

#### 问题4:Spring Boot Actuator 是什么？有什么作用？

```java
// 1.作用：提供生产环境的监控和管理功能。
// 常用端点（Endpoints）：
  // 1.1 /actuator/health：应用健康状态（DB, Redis, Disk 等）。
  // 1.2 /actuator/metrics：JVM 内存、CPU、HTTP 请求量等指标。
  // 1.3 /actuator/info：应用版本信息。
  // 1.4 /actuator/env：环境变量。
  // 1.5 /actuator/threaddump：线程堆栈。
```
---

#### 问题5:SpringBoot启动的核心流程

```java
// 1.初始化：创建 SpringApplication 对象，推断应用类型（Servlet/Reactive/None），加载初始化器（Initializers）和监听器（Listeners）。
// 2.环境准备：创建并配置 Environment（加载 application.properties/yml 及命令行参数）。
// 3.上下文创建：根据应用类型创建对应的 ApplicationContext（如 AnnotationConfigServletWebServerApplicationContext）。
// 4.刷新上下文（refreshContext）：这是最核心的一步，执行标准的 Spring 容器刷新流程（扫描 Bean、实例化、注入、初始化），同时触发自动配置。
// 5.启动内嵌容器：如果是 Web 应用，在此阶段启动内嵌的 Tomcat/Jetty/Undertow。
// 6.执行 Runner：调用所有 CommandLineRunner 和 ApplicationRunner 接口的 run 方法。
```
---
