# Spring & SpringBoot 面试知识点复习指南

> 📚 本文档整理了Spring和SpringBoot面试高频知识点，适合面试前快速复习。

---

## 📋 目录

1. [Spring Core 核心知识](#spring-core-核心知识)
2. [SpringBoot 核心知识](#springboot-核心知识)
3. [Spring MVC](#spring-mvc)
4. [Spring AOP](#spring-aop)
5. [Spring 事务管理](#spring-事务管理)
6. [Spring Cloud 微服务](#spring-cloud-微服务)
7. [SpringBoot 3.x 新特性](#springboot-3x-新特性)
8. [常见面试题精选](#常见面试题精选)

---

## 🎯 Spring Core 核心知识

### 1. IoC (控制反转) / DI (依赖注入)

**什么是IoC？**
- IoC（Inversion of Control）是一种设计思想，将对象的创建和依赖关系的管理交给Spring容器
- 传统方式：对象自己创建依赖对象
- IoC方式：容器负责创建和注入依赖对象

**DI的实现方式：**
```java
// 1. 构造器注入（推荐）
@Service
public class UserService {
    private final UserRepository userRepository;

    @Autowired
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}

// 2. Setter注入
@Service
public class UserService {
    private UserRepository userRepository;

    @Autowired
    public void setUserRepository(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}

// 3. 字段注入（不推荐）
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;
}
```


**构造器注入为何推荐？**
- 保证依赖不可变（`final` 字段）
- 对象构造完成即可用，避免空指针
- 方便单元测试（无需启动容器即可注入 Mock）
- Spring 4.3+ 单构造器时 `@Autowired` 可省略

**Lombok 简化写法：**
```java
@Service
@RequiredArgsConstructor  // Lombok 自动生成包含 final 字段的构造器
public class UserService {
    private final UserRepository userRepository;
}
```
**IoC容器：**
- `BeanFactory`：基础容器，懒加载
- `ApplicationContext`：高级容器，继承BeanFactory，提供更多企业级功能

---

### 2. Bean 的生命周期

```
实例化 → 属性注入 → Aware接口回调 → BeanPostProcessor前置处理
→ InitializingBean/init-method → BeanPostProcessor后置处理
→ 使用 → DisposableBean/destroy-method → 销毁
```

**完整流程代码示例：**
```java
@Component
public class MyBean implements InitializingBean, DisposableBean, BeanNameAware {

    private String beanName;

    // 1. 构造方法（实例化）
    public MyBean() {
        System.out.println("1. 构造方法调用");
    }

    // 2. BeanNameAware
    @Override
    public void setBeanName(String name) {
        this.beanName = name;
        System.out.println("2. BeanNameAware: " + name);
    }

    // 3. 属性注入后
    @Autowired
    public void setDependency(SomeService service) {
        System.out.println("3. 属性注入");
    }

    // 4. @PostConstruct（先执行，由 BeanPostProcessor 触发）
    @PostConstruct
    public void init() {
        System.out.println("4. @PostConstruct");
    }

    // 5. InitializingBean（后执行）
    @Override
    public void afterPropertiesSet() {
        System.out.println("5. afterPropertiesSet");
    }

    // 6. DisposableBean
    @Override
    public void destroy() {
        System.out.println("6. destroy");
    }

    // 7. @PreDestroy
    @PreDestroy
    public void cleanup() {
        System.out.println("7. @PreDestroy");
    }
}
```

---

### 3. Bean 的作用域

| 作用域 | 描述 | 使用场景 |
|--------|------|----------|
| `singleton` | 默认，单例模式 | 无状态的Service、Repository |
| `prototype` | 每次获取都创建新实例 | 有状态的对象 |
| `request` | 每个HTTP请求一个实例 | Web应用 |
| `session` | 每个HTTP会话一个实例 | Web应用 |
| `application` | 每个ServletContext一个实例 | Web应用 |
| `websocket` | 每个WebSocket会话一个实例 | WebSocket应用 |

```java
@Component
@Scope("prototype")
public class PrototypeBean {
    // 每次注入都会创建新实例
}
```

---

### 4. BeanFactory vs ApplicationContext

| 特性 | BeanFactory | ApplicationContext |
|------|-------------|-------------------|
| Bean实例化 | 懒加载 | 预加载 |
| 国际化 | 不支持 | 支持 |
| 事件发布 | 不支持 | 支持 |
| AOP | 需手动配置 | 自动集成 |
| 资源访问 | 基础 | 支持ResourcePatternResolver |

---

### 5. 循环依赖问题

**什么是循环依赖？**
```java
@Service
public class ServiceA {
    @Autowired
    private ServiceB serviceB;
}

@Service
public class ServiceB {
    @Autowired
    private ServiceA serviceA;
}
```

**三级缓存解决方案：**

| 缓存级别 | 名称 | 存储内容 |
|----------|------|----------|
| 一级缓存 | singletonObjects | 完整的Bean对象 |
| 二级缓存 | earlySingletonObjects | 提前曝光的Bean（半成品） |
| 三级缓存 | singletonFactories | Bean工厂（ObjectFactory） |

**解决流程：**
1. 创建ServiceA，将工厂放入三级缓存
2. 填充属性时发现依赖ServiceB
3. 创建ServiceB，将工厂放入三级缓存
4. 填充ServiceB属性时发现依赖ServiceA
5. 从三级缓存获取ServiceA的工厂，创建早期引用，放入二级缓存
6. ServiceB完成初始化，放入一级缓存
7. ServiceA完成初始化，放入一级缓存

**注意：** 构造器注入的循环依赖无法解决，必须使用`@Lazy`延迟加载。

> ⚠️ **SpringBoot 3.x（Spring 6.x）默认禁止循环依赖！** 如需启用，须在 `application.yml` 中配置：
> ```yaml
> spring:
>   main:
>     allow-circular-references: true
> ```
> 最佳实践：重构代码消除循环依赖（抽取出公共逻辑到第三个类），而非依赖三级缓存。

---

## 🚀 SpringBoot 核心知识

### 1. 自动配置原理

**核心注解：**
```java
@SpringBootApplication
    = @SpringBootConfiguration
    + @EnableAutoConfiguration
    + @ComponentScan
```

**自动配置流程：**
1. `@EnableAutoConfiguration` 触发自动配置
2. 通过 `SpringFactoriesLoader` 加载 `META-INF/spring.factories`
3. 根据 `@Conditional` 系列注解判断是否生效
4. 配置类注册到IoC容器

**spring.factories vs AutoConfiguration.imports：**

| 版本 | 配置文件 |
|------|----------|
| SpringBoot 2.x | `META-INF/spring.factories` |
| SpringBoot 2.7+ / 3.x | `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` |

```text
# SpringBoot 3.x 新方式（推荐）
# 文件: META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.example.autoconfigure.RedisAutoConfiguration
com.example.autoconfigure.MongoAutoConfiguration
```

> ⚠️ `spring.factories` 在 SpringBoot 3.x 中仍兼容，但已标记废弃（deprecated）。

**新增注解 `@AutoConfiguration`：**
```java
// 旧方式（SpringBoot 2.x）
@Configuration
public class MyAutoConfiguration { }

// 新方式（SpringBoot 2.7+）
@AutoConfiguration  // 替代 @Configuration，语义更明确
public class MyAutoConfiguration { }
```

**条件注解：**
```java
@ConditionalOnClass(RedisOperations.class)      // 类路径存在时生效
@ConditionalOnMissingBean(RedisTemplate.class)   // 容器中没有该Bean时生效
@ConditionalOnProperty(prefix = "redis", name = "enabled", havingValue = "true")
@ConditionalOnWebApplication                     // Web应用时生效
```

---

### 2. SpringBoot Starter 原理

**Starter组成：**
```
spring-boot-starter-xxx
├── pom.xml                    # 依赖管理
├── spring.factories           # 自动配置类
└── xxxAutoConfiguration.java  # 配置类
```

**自定义Starter示例：**

```java
// 1. 配置属性类
@ConfigurationProperties(prefix = "mystarter")
public class MyStarterProperties {
    private String host = "localhost";
    private int port = 6379;
    // getter/setter
}

// 2. 自动配置类
@AutoConfiguration
@ConditionalOnClass(MyService.class)
@EnableConfigurationProperties(MyStarterProperties.class)
public class MyStarterAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public MyService myService(MyStarterProperties properties) {
        return new MyService(properties.getHost(), properties.getPort());
    }
}

// 3. spring.factories
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.example.mystarter.MyStarterAutoConfiguration
```

---

### 3. application.yml 加载优先级

```
0. 命令行参数 --server.port=9090                  ← 最高优先级
0. 系统属性 -Dserver.port=9090
0. 操作系统环境变量 SERVER_PORT=9090
1. file:./config/          (项目config目录)
2. file:./config/*/        (项目config子目录)
3. file:./                 (项目根目录)
4. classpath:/config/      (类路径config目录)
5. classpath:/             (类路径根目录)
```

**多环境配置：**
```yaml
# application.yml
spring:
  profiles:
    active: dev

---
# application-dev.yml
server:
  port: 8080

---
# application-prod.yml
server:
  port: 80
```

**`spring.config.import` ???????SpringBoot 2.4+??**
```yaml
spring:
  config:
    import:
      - optional:file:./local.yml          # ??????
      - optional:nacos:localhost:8848       # ???????
```

---

## 🌐 Spring MVC

### 1. 请求处理流程

```
客户端请求 → DispatcherServlet → HandlerMapping → HandlerInterceptor
→ HandlerAdapter → Controller → ModelAndView → ViewResolver → View → 响应
```

**核心组件：**
- `DispatcherServlet`：前端控制器，统一入口
- `HandlerMapping`：请求映射到处理器
- `HandlerAdapter`：执行处理器
- `ViewResolver`：视图解析器
- `HandlerInterceptor`：拦截器

---

### 2. 拦截器 vs 过滤器

| 特性 | Filter (过滤器) | Interceptor (拦截器) |
|------|----------------|---------------------|
| 规范 | Servlet规范 | Spring MVC |
| 作用范围 | 所有请求 | 只对Controller |
| 依赖 | 不依赖Spring | 依赖Spring |
| 访问Spring Bean | 不能直接注入（可借助 DelegatingFilterProxy） | 可以 |
| 执行顺序 | 在Interceptor之前 | 在Interceptor之后 |

**拦截器示例：**
```java
@Component
public class AuthInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler) throws Exception {
        // 前置处理
        String token = request.getHeader("Authorization");
        if (token == null) {
            response.setStatus(401);
            return false;
        }
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request,
                          HttpServletResponse response,
                          Object handler,
                          ModelAndView modelAndView) throws Exception {
        // 后置处理
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
                               HttpServletResponse response,
                               Object handler,
                               Exception ex) throws Exception {
        // 完成后处理
    }
}

// 注册拦截器
@Configuration
public class WebMvcConfig implements WebMvcConfigurer {
    @Autowired
    private AuthInterceptor authInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(authInterceptor)
                .addPathPatterns("/api/**")
                .excludePathPatterns("/api/login");
    }
}
```

**补充：`OncePerRequestFilter`（保证一次请求只执行一次过滤）**
```java
@Component
public class AuthFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain chain)
            throws ServletException, IOException {
        // 解决 forward/include 导致重复执行的问题
        chain.doFilter(request, response);
    }
}
```

---

### 3. 全局异常处理

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // 自定义业务异常
    @ExceptionHandler(BusinessException.class)
    public Result handleBusinessException(BusinessException e) {
        return Result.error(e.getCode(), e.getMessage());
    }

    // 参数校验异常
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result handleValidationException(MethodArgumentNotValidException e) {
        String message = e.getBindingResult().getAllErrors().stream()
                .map(DefaultMessageSourceResolvable::getDefaultMessage)
                .collect(Collectors.joining(", "));
        return Result.error(400, message);
    }

    // 其他未知异常
    @ExceptionHandler(Exception.class)
    public Result handleException(Exception e) {
        log.error("未知异常", e);
    return Result.error(500, "服务器内部错误");
    }
}
```

**补充：`@ResponseStatus` 和 SpringBoot 3.x ProblemDetail (RFC 9457)**
```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ResourceNotFoundException extends RuntimeException { }

// SpringBoot 3.x 新增 ProblemDetail
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException e) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.NOT_FOUND);
        pd.setTitle("资源未找到");
        pd.setDetail(e.getMessage());
        pd.setProperty("timestamp", Instant.now());
        return pd;
    }
}
```

---

## 🔄 Spring AOP

### 1. AOP 核心概念

| 概念 | 说明 |
|------|------|
| Aspect | 切面，横切关注点的模块化 |
| Join Point | 连接点，程序执行的特定点 |
| Advice | 通知，在连接点执行的动作 |
| Pointcut | 切点，匹配连接点的表达式 |
| Weaving | 织入，将切面应用到目标对象 |

### 2. 通知类型

```java
@Aspect
@Component
public class LogAspect {

    // 前置通知
    @Before("execution(* com.example.service.*.*(..))")
    public void before(JoinPoint joinPoint) {
        System.out.println("方法执行前: " + joinPoint.getSignature().getName());
    }

    // 后置通知
    @After("execution(* com.example.service.*.*(..))")
    public void after(JoinPoint joinPoint) {
        System.out.println("方法执行后: " + joinPoint.getSignature().getName());
    }

    // 返回通知
    @AfterReturning(pointcut = "execution(* com.example.service.*.*(..))", returning = "result")
    public void afterReturning(Object result) {
        System.out.println("返回结果: " + result);
    }

    // 异常通知
    @AfterThrowing(pointcut = "execution(* com.example.service.*.*(..))", throwing = "ex")
    public void afterThrowing(Exception ex) {
        System.out.println("异常: " + ex.getMessage());
    }

    // 环绕通知
    @Around("execution(* com.example.service.*.*(..))")
    public Object around(ProceedingJoinPoint joinPoint) throws Throwable {
        System.out.println("环绕前");
        Object result = joinPoint.proceed();
        System.out.println("环绕后");
        return result;
    }
}
```

### 3. JDK 动态代理 vs CGLIB

| 特性 | JDK动态代理 | CGLIB |
|------|------------|-------|
| 要求 | 目标类必须实现接口 | 目标类不能是final |
| 原理 | 基于接口 | 基于继承 |
| 性能 | 调用慢，创建快 | 调用快，创建慢 |
| Spring默认 | 有接口时使用 | 无接口时使用 |

### 4. AOP 自调用失效问题

与 `@Transactional` 一样，AOP 基于代理，同类内方法互相调用不经过代理，切面不会生效：

```java
@Service
public class UserService {
    public void methodA() {
        this.methodB();  // 自调用，AOP 不生效！
    }
    
    @Loggable  // 自定义 AOP 注解
    public void methodB() { }
}

// 解决方案：注入自身代理调用
@Service
public class UserService {
    @Autowired
    @Lazy
    private UserService self;

    public void methodA() {
        self.methodB();  // 经过代理，AOP 生效
    }
}
```

**Execution 表达式速查：**
```
execution(* com.example.service.*.*(..))
         ┬ ───────────┬────────── ┬ ┬ ─┬
         │      包路径      类名   方法名 参数
      返回值
```

---

## 💰 Spring 事务管理

### 1. @Transactional 注解

```java
@Service
public class UserService {

    @Transactional(
        propagation = Propagation.REQUIRED,     // 传播行为
        isolation = Isolation.DEFAULT,          // 隔离级别
        timeout = 30,                           // 超时时间
        readOnly = false,                       // 是否只读
        rollbackFor = Exception.class,          // 回滚异常
        noRollbackFor = BusinessException.class // 不回滚异常
    )
    public void transfer(Long fromId, Long toId, BigDecimal amount) {
        // 业务逻辑
    }
}
```

### 2. 事务传播行为

| 传播行为 | 说明 |
|----------|------|
| `REQUIRED` | 默认，有事务就加入，没有就创建 |
| `REQUIRES_NEW` | 总是创建新事务，挂起当前事务 |
| `NESTED` | 有事务就创建嵌套事务，没有就创建新事务 |
| `SUPPORTS` | 有事务就加入，没有就以非事务运行 |
| `NOT_SUPPORTED` | 以非事务运行，挂起当前事务 |
| `MANDATORY` | 必须在事务中，否则抛异常 |
| `NEVER` | 必须在非事务中，否则抛异常 |

### 2.1 事务隔离级别

| 隔离级别 | 说明 | 解决问题 |
|----------|------|----------|
| `DEFAULT` | 使用数据库默认级别 | — |
| `READ_UNCOMMITTED` | 读未提交 | 无（性能最高） |
| `READ_COMMITTED` | 读已提交 | 脏读 |
| `REPEATABLE_READ` | 可重复读 | 脏读、不可重复读 |
| `SERIALIZABLE` | 串行化 | 脏读、不可重复读、幻读 |

### 2.2 NESTED 与 REQUIRES_NEW 的区别

- `REQUIRES_NEW`：内外事务完全独立，外层回滚不影响内层
- `NESTED`：内层是外层的子事务，外层回滚时内层一起回滚；依赖数据库 Savepoint 机制，JPA/Hibernate 不完全支持

### 3. 事务失效场景

1. **方法不是public** - @Transactional只能用于public方法
2. **自调用** - 同一个类中方法调用，不经过代理
3. **异常被catch** - 异常被吞掉，不会触发回滚
4. **抛出非RuntimeException** - 默认只回滚RuntimeException
5. **数据库不支持事务** - 如MyISAM引擎
6. **没有被Spring管理** - 类没有@Service等注解

**解决方案：**
```java
// 1. 自调用问题 - 注入自身代理
@Service
public class UserService {
    @Autowired
    @Lazy
    private UserService self;

    public void methodA() {
        self.methodB(); // 通过代理调用
    }

    @Transactional
    public void methodB() {
        // 事务生效
    }
}

// 2. 指定回滚异常
@Transactional(rollbackFor = Exception.class)
public void method() throws Exception {
    // 所有异常都会回滚
}
```

### 4. 类级别 @Transactional

```java
@Service
@Transactional(readOnly = true)  // 类级别：所有方法默认只读
public class UserService {

    @Transactional(readOnly = false)  // 方法级别：覆盖类级别
    public void save(User user) { }

    public User findById(Long id) { }  // 继承类级别：readOnly = true
}
```

### 5. 编程式事务 TransactionTemplate

```java
@Service
public class UserService {
    @Autowired
    private TransactionTemplate transactionTemplate;

    public void complexOperation() {
        transactionTemplate.execute(status -> {
            doSomething();
            // 手动设置回滚点
            Object savepoint = status.createSavepoint();
            try {
                doSomethingRisky();
            } catch (Exception e) {
                status.rollbackToSavepoint(savepoint);
            }
            return null;
        });
    }
}
```

---

## ☁️ Spring Cloud 微服务## ☁️ Spring Cloud 微服务

### 1. 核心组件

```
                 ┌─────────────────┐
                 │   API Gateway   │
                 │  (Spring Cloud  │
                 │    Gateway)     │
                 └────────┬────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
        ▼                 ▼                 ▼
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│   Service A   │ │   Service B   │ │   Service C   │
│  (User)       │ │  (Order)      │ │  (Product)    │
└───────┬───────┘ └───────┬───────┘ └───────┬───────┘
        │                 │                 │
        └─────────────────┼─────────────────┘
                          │
                 ┌────────┴────────┐
                 │  Service Registry│
                 │  (Nacos/Eureka) │
                 └─────────────────┘
```

### 2. 服务注册与发现 (Nacos)

```yaml
# application.yml
spring:
  cloud:
    nacos:
      discovery:
        server-addr: localhost:8848
        namespace: dev
        group: DEFAULT_GROUP
```

```java
// 启用服务发现
@SpringBootApplication
@EnableDiscoveryClient
public class UserServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }
}
```

### 3. OpenFeign 声明式调用

```java
// 定义Feign接口
@FeignClient(name = "order-service", fallback = OrderClientFallback.class)
public interface OrderClient {

    @GetMapping("/api/orders/{userId}")
    List<Order> getOrdersByUserId(@PathVariable("userId") Long userId);

    @PostMapping("/api/orders")
    Order createOrder(@RequestBody OrderDTO orderDTO);
}

// 降级处理
@Component
public class OrderClientFallback implements OrderClient {
    @Override
    public List<Order> getOrdersByUserId(Long userId) {
        return Collections.emptyList();
    }

    @Override
    public Order createOrder(OrderDTO orderDTO) {
        throw new RuntimeException("服务降级");
    }
}
```

### 4. 服务熔断与降级 (Sentinel)

```java
@SentinelResource(
    value = "getOrder",
    blockHandler = "getOrderBlockHandler",
    fallback = "getOrderFallback"
)
public Order getOrder(Long orderId) {
    return orderClient.getOrder(orderId);
}

// 限流降级
public Order getOrderBlockHandler(Long orderId, BlockException ex) {
    return new Order("降级订单");
}

// 异常降级
public Order getOrderFallback(Long orderId, Throwable ex) {
    return new Order("异常降级");
}
```

**Sentinel 限流规则：**
```java
@Bean
public FlowRule flowRule() {
    FlowRule rule = new FlowRule();
    rule.setResource("getOrder");
    rule.setGrade(RuleConstant.FLOW_GRADE_QPS);
    rule.setCount(100); // QPS限制为100
    return rule;
}
```

### 5. Spring Cloud Gateway

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/api/user/**
          filters:
            - StripPrefix=1

        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/order/**
          filters:
            - name: CircuitBreaker
              args:
                name: order-circuit
                fallbackUri: forward:/fallback
```

### 6. Spring Cloud 与 SpringBoot 版本对应

| Spring Cloud | SpringBoot |
|-------------|------------|
| Hoxton | 2.2.x, 2.3.x |
| 2020.0.x | 2.4.x, 2.5.x |
| 2021.0.x | 2.6.x, 2.7.x |
| 2022.0.x | 3.0.x |
| 2023.0.x | 3.1.x, 3.2.x |
| 2024.0.x | 3.3.x |

### 7. Nacos 配置中心

```yaml
spring:
  cloud:
    nacos:
      config:
        server-addr: localhost:8848
        namespace: dev
        group: DEFAULT_GROUP
        file-extension: yaml
        shared-configs:
          - data-id: common-config.yaml
            group: DEFAULT_GROUP
            refresh: true
```

```java
@RestController
@RefreshScope  // 配置变更后自动刷新
public class ConfigController {
    @Value("${app.timeout:3000}")
    private int timeout;
}
```

---

## 🆕 SpringBoot 3.x 新特性

### 1. Java 17+ 要求

SpringBoot 3.x 要求 Java 17 或更高版本，利用新特性：
- Records
- Sealed Classes
- Pattern Matching
- Text Blocks

### 2. Jakarta EE 迁移

```java
// SpringBoot 2.x
import javax.servlet.http.HttpServletRequest;
import javax.persistence.Entity;

// SpringBoot 3.x
import jakarta.servlet.http.HttpServletRequest;
import jakarta.persistence.Entity;
```

### 3. GraalVM 原生镜像

```xml
<plugin>
    <groupId>org.graalvm.buildtools</groupId>
    <artifactId>native-maven-plugin</artifactId>
</plugin>
```

```bash
# 构建原生镜像
mvn -Pnative native:compile
```

**注意事项：**
- 反射需要配置 `reflect-config.json`
- 资源文件需要配置 `resource-config.json`
- 动态代理有限制

### 4. 虚拟线程支持

```java
// 启用虚拟线程
@Bean
public TomcatProtocolHandlerCustomizer<?> protocolHandlerVirtualThreadExecutorCustomizer() {
    return protocolHandler -> {
        protocolHandler.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
    };
}
```

```yaml
# application.yml
spring:
  threads:
    virtual:
      enabled: true
```

### 5. HTTP Interface Client

```java
// 定义HTTP接口
public interface UserClient {
    @GetExchange("/api/users/{id}")
    User getUser(@PathVariable Long id);

    @PostExchange("/api/users")
    User createUser(@RequestBody User user);
}

// 配置
@Bean
public UserClient userClient() {
    HttpServiceProxyFactory factory = HttpServiceProxyFactory
            .builderFor(WebClientAdapter.create())
            .build();
    return factory.createClient(UserClient.class);
}
```

### 6. 可观测性 (Observability)

**核心组件架构：**
```
日志(Logging) → 指标(Metrics) → 追踪(Tracing)
     SLF4J         Micrometer     Micrometer Tracing
                                       ↓
                                  OpenTelemetry / Brave
```

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
```

```java
// 自动追踪
@RestController
public class UserController {
    @GetMapping("/users/{id}")
    public User getUser(@PathVariable Long id) {
        // 自动创建Span
        return userService.getUser(id);
    }
}
```

### 7. AOT 编译

```bash
# SpringBoot 3.x 支持 AOT (Ahead-of-Time) 编译，提前替换运行时反射
mvn spring-boot:aot-process
```

> AOT 在编译期处理反射、代理等逻辑，大幅提升启动速度，是 GraalVM 原生镜像的前置步骤。

---## ❓ 常见面试题精选

### Q1: Spring Bean的默认作用域是什么？
**A:** 默认是`singleton`（单例），整个Spring容器中只有一个实例。

---

### Q2: @Autowired和@Resource的区别？
**A:**
- `@Autowired`：Spring 注解，默认按类型注入（byType），配合 `@Qualifier` 可按名称
- `@Resource`：JSR-250 注解，默认按名称注入（byName），找不到再按类型（byType），不能配合 `@Qualifier`

---

### Q3: SpringBoot自动配置原理？
**A:**
1. `@SpringBootApplication`包含`@EnableAutoConfiguration`
2. 通过`SpringFactoriesLoader`加载`META-INF/spring.factories`
3. 根据`@Conditional`条件注解判断是否生效
4. 配置类注册到IoC容器

---

### Q4: 如何解决循环依赖？
**A:** 使用三级缓存：
- 一级缓存：完整Bean
- 二级缓存：早期引用（半成品Bean）
- 三级缓存：Bean工厂

注意：构造器注入无法解决，需使用`@Lazy`

---

### Q5: @Transactional失效的场景？
**A:**
1. 方法非public
2. 自调用（同一类内调用）
3. 异常被catch吞掉
4. 抛出非RuntimeException
5. 数据库不支持事务
6. 类未被Spring管理

---

### Q6: Filter和Interceptor的区别？
**A:**
- Filter是Servlet规范，作用于所有请求
- Interceptor是Spring MVC，只作用于Controller
- Filter不能访问Spring Bean，Interceptor可以

---

### Q7: Spring Cloud核心组件有哪些？
**A:**
- 服务注册：Nacos/Eureka
- 服务调用：OpenFeign
- 负载均衡：LoadBalancer
- 熔断降级：Sentinel/Resilience4j
- 网关：Spring Cloud Gateway
- 配置中心：Nacos Config

---

### Q8: SpringBoot 3.x主要变化？

**A:**
1. 要求Java 17+
2. javax.* → jakarta.*
3. 支持GraalVM原生镜像
4. 支持虚拟线程
5. HTTP Interface Client
6. 增强可观测性

---

### Q9: Spring Boot 启动流程？

**A:**
1. 创建 `SpringApplication` 实例
2. 推断应用类型（Reactive 还是 Servlet）
3. 加载 `ApplicationContextInitializer` 和 `ApplicationListener`
4. 推断 main 类
5. 准备环境 `Environment`，加载配置文件
6. 打印 Banner
7. 创建 `ApplicationContext`
8. 执行 `ApplicationContextInitializer`
9. 加载 Bean 定义，执行自动配置
10. 刷新上下文，实例化所有 Bean
11. 执行 `CommandLineRunner` 和 `ApplicationRunner`
12. 应用启动完成

---

### Q10: 如何自定义一个 Starter？

**A:**
1. 创建 Maven 项目，命名规范：`xxx-spring-boot-starter`
2. 定义 `XxxProperties` 配置属性类（`@ConfigurationProperties`）
3. 实现核心 Service 类
4. 编写 `XxxAutoConfiguration` 自动配置类（3.x 用 `@AutoConfiguration`）
5. 在 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 中注册
6. `pom.xml` 中 `optional=true` 标记依赖，避免强依赖传递

---

### Q11: Spring 用了哪些设计模式？

**A:**

| 设计模式 | Spring 中的应用 |
|----------|----------------|
| 工厂模式 | `BeanFactory`, `ApplicationContext` |
| 单例模式 | 默认 Bean 作用域 `singleton` |
| 代理模式 | AOP 实现（JDK 动态代理 / CGLIB） |
| 模板模式 | `JdbcTemplate`, `RestTemplate`, `TransactionTemplate` |
| 观察者模式 | `ApplicationEvent` / `@EventListener` |
| 策略模式 | `InstantiationStrategy`, `HandlerAdapter` |
| 适配器模式 | `HandlerAdapter`, `AdvisorAdapter` |
| 装饰器模式 | `BeanWrapper`, `ServerHttpRequestDecorator` |

---

## 📚 学习资源推荐## 📚 学习资源推荐

- [Spring官方文档](https://spring.io/projects/spring-boot)
- [SpringBoot参考指南](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Baeldung Spring教程](https://www.baeldung.com/spring-tutorial)
- [Spring Cloud官方文档](https://spring.io/projects/spring-cloud)

---

**最后更新：2026年6月**

> 💡 **面试技巧：** 回答问题时先说结论，再展开细节，最后结合实际项目经验说明。





















