# Spring & SpringBoot 面试指南 — 优化笔记

> 本文档针对 README.md 中的内容进行补充、修正和优化建议，按章节排列。

---

## 1. Spring Core 核心知识

### 1.1 IoC / DI — 补充

**构造器注入为何推荐？**
- 保证依赖不可变（`final` 字段）
- 对象构造完成即可用，避免空指针
- 方便单元测试（无需启动容器即可注入 Mock）
- Spring 4.3+ 单构造器时 `@Autowired` 可省略

**缺失：Lombok 简化写法**
```java
@Service
@RequiredArgsConstructor
public class UserService {
    private final UserRepository userRepository;
    // Lombok 自动生成构造器，无需手写
}
```

**缺失：`@Resource` 示例**
```java
@Service
public class UserService {
    @Resource(name = "userRepositoryImpl")  // 默认按名称，找不到再按类型
    private UserRepository userRepository;
}
```

---

### 1.2 Bean 生命周期 — **顺序修正（重要）**

文档中的代码示例顺序有误。Spring 实际执行顺序是：

```
@PostConstruct  →  InitializingBean.afterPropertiesSet()  →  自定义 init-method
```

即 `@PostConstruct` 在 `afterPropertiesSet()` **之前**执行，而非之后。

```java
@Component
public class MyBean implements InitializingBean {
    
    // 1. 构造方法（实例化）
    public MyBean() {
        System.out.println("1. 构造方法");
    }
    
    // 2. 属性注入
    @Autowired
    public void setDependency(OtherService svc) {
        System.out.println("2. 属性注入");
    }
    
    // 3. @PostConstruct — 最先执行
    @PostConstruct
    public void init() {
        System.out.println("3. @PostConstruct");
    }
    
    // 4. InitializingBean — 其次执行
    @Override
    public void afterPropertiesSet() {
        System.out.println("4. afterPropertiesSet");
    }
    
    // 5. @PreDestroy
    @PreDestroy
    public void cleanup() {
        System.out.println("5. @PreDestroy");
    }
}
```

> 原理：`@PostConstruct` 由 `CommonAnnotationBeanPostProcessor` 在 `postProcessBeforeInitialization()` 中触发，早于 `afterPropertiesSet()`。

---

### 1.3 Bean 作用域 — 补充

**缺失的重要作用域：**
| 作用域 | 说明 |
|--------|------|
| `@RefreshScope` | Spring Cloud 提供的热刷新作用域，配合 Config 中心动态刷新配置 |

```java
@RestController
@RefreshScope  // 配置变更后调用 /actuator/refresh 即可热更新
public class ConfigController {
    @Value("${app.message}")
    private String message;
}
```

---

### 1.4 循环依赖 — **SpringBoot 3.x 重大变更（重要）**

**SpringBoot 3.x（Spring 6.x）默认禁止循环依赖！**

```yaml
# SpringBoot 3.x 如需启用循环依赖，须显式开启
spring:
  main:
    allow-circular-references: true
```

- Spring 团队推荐用构造器注入，而构造器注入天然禁止循环依赖
- 最佳实践：重构代码消除循环依赖（如抽取出公共逻辑到第三个类）
- 实在无法重构时才用 `@Lazy` 打破循环

---

## 2. SpringBoot 核心知识

### 2.1 自动配置原理 — **SpringBoot 3.x 重大变更（重要）**

**`spring.factories` 已废弃！**

SpringBoot 2.7 引入了新的自动配置注册方式，3.x 中推荐使用：

| 版本 | 配置文件 |
|------|----------|
| SpringBoot 2.x | `META-INF/spring.factories` |
| SpringBoot 2.7+ / 3.x | `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` |

```text
# 新方式（SpringBoot 3.x 推荐）
# 文件路径: META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.example.autoconfigure.RedisAutoConfiguration
com.example.autoconfigure.MongoAutoConfiguration
```

**新增注解：`@AutoConfiguration`**
```java
// 旧方式
@Configuration
public class MyAutoConfiguration { }

// 新方式（SpringBoot 2.7+）
@AutoConfiguration  // 替代 @Configuration，语义更明确
public class MyAutoConfiguration { }
```

**缺失的条件注解：**
```java
@ConditionalOnBean(DataSource.class)           // 容器中有指定Bean时生效
@ConditionalOnMissingClass("com.example.Xxx")  // 类路径不存在时生效
@ConditionalOnExpression("${app.feature.enabled:true}")  // SpEL表达式
@ConditionalOnJava(range = ConditionalOnJava.Range.EQUAL_OR_NEWER, value = JavaVersion.JAVA_17)
```

---

### 2.2 application.yml 加载优先级 — 补充

**缺失最高优先级来源：命令行参数和系统属性**
```
0. 命令行参数 (--server.port=9090)         ← 最高优先级
0. 系统属性 (-Dserver.port=9090)
0. 操作系统环境变量 (SERVER_PORT=9090)
1. file:./config/
2. file:./config/*/
3. file:./
4. classpath:/config/
5. classpath:/
```

**缺失：`spring.config.import`**
```yaml
# SpringBoot 2.4+ 引入，用于导入外部配置
spring:
  config:
    import:
      - optional:file:./local.yml          # 可选外部文件
      - optional:nacos:${NACOS_ADDR}       # 从配置中心导入
```

---

## 3. Spring MVC

### 3.1 请求处理流程 — 补充

**缺失：`@ResponseStatus` 注解**
```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ResourceNotFoundException extends RuntimeException { }
```

**缺失：SpringBoot 3.x ProblemDetail (RFC 9457)**
```java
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

### 3.2 拦截器 vs 过滤器 — **修正与补充**

**修正：Filter 可以访问 Spring Bean**

文档中说 Filter "不能" 访问 Spring Bean，这不准确。实践中通过 `DelegatingFilterProxy` 可以让 Filter 访问 Spring 容器：

```java
// Spring Security 就是这样做的
@Bean
public FilterRegistrationBean<MyFilter> myFilter(SomeBean springBean) {
    FilterRegistrationBean<MyFilter> reg = new FilterRegistrationBean<>();
    reg.setFilter(new MyFilter(springBean));  // 构造函数传入 Spring Bean
    return reg;
}
```

**补充：`OncePerRequestFilter`**
```java
// 保证一次请求只执行一次过滤（解决 forward/include 重复执行问题）
@Component
public class AuthFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                     HttpServletResponse response,
                                     FilterChain chain) {
        // 过滤逻辑
        chain.doFilter(request, response);
    }
}
```

---

## 4. Spring AOP

### 4.1 缺失：AOP 自调用问题

与 `@Transactional` 一样，AOP 基于代理，同类内方法相互调用不经过代理，切面不会生效：

```java
@Service
public class UserService {
    public void methodA() {
        this.methodB();  // 自调用，AOP 不生效！
    }
    
    @Loggable  // 自定义 AOP 注解
    public void methodB() { }
}

// 解决方案：通过代理调用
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

### 4.2 缺失：Execution 表达式速查

```
execution(* com.example.service.*.*(..))
         ┬ ───────────┬────────── ┬ ┬ ─┬
         │      包路径      类名   方法名 参数
      返回值
```

---

## 5. Spring 事务管理

### 5.1 缺失：事务隔离级别

| 隔离级别 | 说明 | 解决问题 |
|----------|------|----------|
| `DEFAULT` | 使用数据库默认级别 | — |
| `READ_UNCOMMITTED` | 读未提交 | 无（性能最高） |
| `READ_COMMITTED` | 读已提交 | 脏读 |
| `REPEATABLE_READ` | 可重复读 | 脏读、不可重复读 |
| `SERIALIZABLE` | 串行化 | 脏读、不可重复读、幻读 |

### 5.2 缺失：类级别 @Transactional

```java
@Service
@Transactional(readOnly = true)  // 类级别：所有方法默认只读
public class UserService {
    
    @Transactional(readOnly = false)  // 方法级别：覆盖类级别
    public void save(User user) { }
    
    public User findById(Long id) { }  // 继承类级别：readOnly = true
}
```

### 5.3 缺失：编程式事务 TransactionTemplate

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
                doSomethingRisk();
            } catch (Exception e) {
                status.rollbackToSavepoint(savepoint);
            }
            
            return null;
        });
    }
}
```

### 5.4 传播行为 NESTED 补充

文档中 `NESTED` 的解释不完整：

- `NESTED` 与 `REQUIRES_NEW` 的区别：外层事务回滚时，`REQUIRES_NEW` 的内层事务不受影响；`NESTED` 的内层事务随外层一起回滚
- `NESTED` 依赖数据库 Savepoint 机制，JPA/Hibernate 不完全支持，MyBatis-Plus + JDBC 可以

---

## 6. Spring Cloud 微服务

### 6.1 缺失：Spring Cloud 与 SpringBoot 版本对应

| Spring Cloud | SpringBoot |
|-------------|------------|
| Hoxton | 2.2.x, 2.3.x |
| 2020.0.x | 2.4.x, 2.5.x |
| 2021.0.x | 2.6.x, 2.7.x |
| 2022.0.x | 3.0.x |
| 2023.0.x | 3.1.x, 3.2.x |
| 2024.0.x | 3.3.x |

### 6.2 缺失：Nacos 配置中心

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
// 动态刷新
@RestController
@RefreshScope
public class ConfigController {
    @Value("${app.timeout:3000}")
    private int timeout;
}
```

---

## 7. SpringBoot 3.x 新特性 — 补充

### 7.1 缺失：Observability 详细说明

文档只提到了自动追踪，需要补充核心组件：

```
日志(Logging) → 指标(Metrics) → 追踪(Tracing)
     SLF4J         Micrometer     Micrometer Tracing
                                       ↓
                                  OpenTelemetry / Brave
```

### 7.2 缺失：AOT 编译

```bash
# SpringBoot 3.x 支持 AOT (Ahead-of-Time) 编译
mvn spring-boot:aot-process
```

AOT 在编译期替换运行时反射，提升启动速度和内存占用，是 GraalVM 原生镜像的前置步骤。

---

## 8. 常见面试题精选 — 补充

### Q9: Spring Boot 启动流程？

1. 创建 `SpringApplication` 实例
2. 推断应用类型（Reactive 还是 Servlet）
3. 加载 `ApplicationContextInitializer` 和 `ApplicationListener`（通过 `spring.factories`）
4. 推断 main 类
5. 准备环境 `Environment`，加载配置文件
6. 打印 Banner
7. 创建 `ApplicationContext`
8. 执行 `ApplicationContextInitializer`
9. 加载 Bean 定义，执行自动配置
10. 刷新上下文，实例化所有 Bean
11. 执行 `CommandLineRunner` 和 `ApplicationRunner`
12. 应用启动完成

### Q10: 如何自定义一个 Starter？

1. 创建 Maven 项目，命名规范：`xxx-spring-boot-starter`
2. 定义 `XxxProperties` 配置属性类（`@ConfigurationProperties`）
3. 实现核心 Service 类
4. 编写 `XxxAutoConfiguration` 自动配置类（SpringBoot 3.x 用 `@AutoConfiguration`）
5. 在 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 中注册（SpringBoot 3.x）
6. `pom.xml` 中 `optional=true` 标记依赖，避免强依赖传递

### Q11: Spring 用了哪些设计模式？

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

## 技术勘误汇总

| 位置 | 原内容 | 问题 | 修正 |
|------|--------|------|------|
| Bean 生命周期 | `afterPropertiesSet` → `@PostConstruct` | **顺序反了**，`@PostConstruct` 先执行 | 调换顺序 |
| 自动配置原理 | 使用 `spring.factories` | SpringBoot 3.x 已废弃该方式 | 改用 `AutoConfiguration.imports` |
| Filter vs Interceptor | Filter "不能访问 Spring Bean" | 不准确，可通过 `DelegatingFilterProxy` 或构造注入 | 改为"原生 Filter 不能直接使用注入，但可借助 DelegatingFilterProxy" |
| 循环依赖 | 仅提到 `@Lazy` | SpringBoot 3.x 默认**禁止**循环依赖 | 补充 `spring.main.allow-circular-references` 配置 |

---

**最后更新：2026年6月7日**
