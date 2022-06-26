# 优惠券微服务后端系统

## 一、优惠券系统的设计思想

### 1.1、整体架构

![系统整体架构图](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\系统整体架构图.jpg) 

### 1.2、优惠券系统存储设计

#### 1.2.1、MySQL 表设计

​	**系统中一共有两张 MySQL 表：**

- **优惠券模板表：优惠券模板是与用户无关的，是对一类优惠券的描述。运营人员通过设定模板，来描述优惠券的各种信息。**

![优惠券模板表](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\优惠券模板表.jpg)

- **用户优惠券表：优惠券模板是用来描述优惠券的，而优惠券表则是记录用户用户优惠券信息。这张表比较简单，除了主键之外，只有5个字段。**

  ![用户优惠券表](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\用户优惠券表.jpg)

#### 1.2.2、Redis 缓存设计

**对于缓存，也是有两类，且都是使用Redis来实现。**

- **优惠券码缓存**

  - **使用Redis实现，KV类型的缓存**
  - **Key是需要有意义的，即最好能够根据Key来识别它对应的是什么数据。且需要注意，Redis这类基础工具往往是通用的，不要与其他的Key有冲突**
  - **由于优惠券码需要一直保持在系统中，等待分发（即等待用户的领取），所以，并不设置过期时间。**

  ***结下来，为了保证优惠券码的Key不冲突，以前缀+主键的形式构成；且使用list类型（当然，使用set也是可以的）来保存优惠券码。***

- **用户优惠券信息缓存**

  - **使用Redis实现，KV类型的缓存**
  - **Key是需要有意义的，即最好能够根据Key来识别它对应的是什么数据。且需要注意，Redis这类基础工具往往是通用的，不要与其他的Key有冲突**
  - **由于优惠券分为3类，为了更加高效的检索，我这里的实现也会使用到三个缓存去实现。且由于每一类优惠券都可能是很多个，这里我选择使用Redis的hash类型**
  - **由于用户数据量比较大，且在MySQL中保存有完整的用户信息。所以，不在Redis中长时间保留用户优惠券信息。需要设置一个过期时间**

**用户优惠券信息缓存的key是前缀 +用户id的形式；value是hash类型，hash的key是优惠券id，hash的value是优惠券信息。**

### 1.3、优惠券模板微服务

#### 1.3.1业务思想

##### **实现了什么样的功能，用到了什么样的技术和方案**

1. **根据运营人员设定的条件（名称、logo、分类、产品线、数量、规则...）构造优惠券模板**

   - 规定优惠券必须有数量限制且**优惠券（分发的）**必须有优惠券码

   - 生成优惠券模板最核心的思想：**异步** + **优惠券码**

     **之所以是异步过程，是因为创建优惠券模板的过程是比较耗时的，HTTP接口不返回是一种不好的用户体验。**

   - 优惠券码的组成：（产品线+类型）前四位+（日期随机数）中间六位+（0-9随机数）后八位

   - 优惠券码一共18位，有两个要求：

     - 不可以重复
     - 有一定的识别性

   ***业务思想如下图所示***

   ![优惠券模板业务思想](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\优惠券模板业务思想.png)

2. **给优惠券模板生成”优惠券码“并保存到Redis中（list）**

   优惠券码是在一个服务实例中**预先生成**的，并放到Redis中，这样做的目的有：

   - **提高异步线程池的效率，自定义线程池实现**
   - **静态单实例生成优惠券码**

   ***业务思想如下图所示***

   ![保存优惠券模板到redis业务思想](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\保存优惠券模板到redis业务思想.jpg)

3. **清理过期的优惠券模板**

   **营人员创建的优惠券模板不可能是一直有效的（模板一旦过期，它所对应的优惠券则不能再分发给用户。但是，已经分发给用户的，可以是不过期的），所以，需要有一个过期机制能够让过期的优惠券不返回给用户展示。我在这里设计了两种实现策略：**

   - 优惠券模板模块中实现一个定时任务，例如每个小时运行一次，定时清理过期的优惠券模板
   - 其他模块从模板模块获取优惠券模板时，自己去判断是否已经过期。之所以需要这样做，是因为定时任务总会存在一个定时间隔的延迟，并不能保证实时的过期

### 1.4、优惠券分发微服务

#### 1.4.1业务思想

##### 1.4.1.1实现了什么样的功能，用到了什么样的技术和方案

1. **根据用户id和优惠券状态查找用户优惠券记录**

   **说明：**

   - **首先，由于我们的系统暂时没有接入用户系统，所以，关于用户相关的创建、校验等功能是没有的，这些会在代码中进行简单的fake，或者叫做mock数据；这其实也很常见，我们在实际的企业级开发中，也会通过这样的方式去完成应用和对应用可用性的验证工作**
   - **第二，我这里把属于用户的优惠券状态（注意，这里所说的优惠券是用户相关的，需要与优惠券模板区分开）定义为三类。可用的和已使用的都是字面意思，过期的指的是超出了优惠券的有效使用期，但是仍未被使用的**
   - **第三，为了提升系统的响应速度，把用户的数据存储于Redis中，也就是与用户相关的优惠券信息都存储于Redis中；可以想象，在将来，展示用户数据的时候，将直接从Redis中读取**
   - **第四，第二条中说到优惠券存在过期的状态，那么，什么时候确定优惠券过期了呢？这里也会使用延迟处理的策略。也就是当用户查看自己优惠券的时候，判断是否存在过期的但是没有被标记的优惠券。如果存在，除了展示用户优惠券信息外，再做额外的过期处理**

   ***业务思想如下图所示***

   ![根据用户id和优惠券状态查找用户优惠券记录](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\根据用户id和优惠券状态查找用户优惠券记录.jpg)

2. **根据用户id查找当前可以领取的优惠券模板**

   - **第一，优惠券模板是一个独立的服务，所以，分发模块需要通过微服务调用去获取模板数据。但是访问任何一个微服务都存在不确定性，所以，这里要有熔断兜底的策略**
   - **第二，从模板服务中获取到的优惠券模板，并不一定都是可领取的，需要去比对优惠券模板的相关限制。例如，有一张优惠券模板A，限制用户只能领取一张可用。那么，如果之前用户已经领取过了，且状态仍是可用状态，则这次就不能再次领取了**

   ***业务思想如下图所示***

   ![根据用户id查找当前可以领取的优惠券模板](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\根据用户id查找当前可以领取的优惠券模板.jpg)

3. **用户领取优惠券**

   **说明：**

   - **第一，优惠券模板是一个独立的服务，所以，分发模块需要通过微服务调用去获取模板数据。但是访问任何一个微服务都存在不确定性，所以，这里要有熔断兜底的策略**
   - **第二，从模板服务中获取到的优惠券模板，并不一定都是可领取的，需要去比对优惠券模板的相关限制。例如，有一张优惠券模板A，限制用户只能领取一张可用。那么，如果之前用户已经领取过了，且状态仍是可用状态，则这次就不能再次领取了**
   - **第三，由于每一张优惠券模板都要求它们所对应的优惠券要有优惠券码，且在生成的时候，直接放入到Redis中。所以，这里需要尝试从Redis中获取优惠券码**
   - **第四，通过了验证，即优惠券模板是可以领取的，且成功获取到了优惠券码，就可以将优惠券写入MySQL和Redis了**

   ***业务思想如下图所示***

   ![用户领取优惠券](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\用户领取优惠券.jpg)

4. **结算（核销）优惠券**

   **说明**

   - **第一，无论是结算还是核销，都需要对前端/客户端传递的参数值进行校验，判断当前用户想要使用的优惠券是否是合法的，合法的标准是属于当前用户且优惠券的状态是可用**
   - **第二，由于我们的分发微服务直接面向用户，而结算这样的功能实际只与优惠券的相关，更细致的说，是只与优惠券模板定义的规则相关。所以，结算功能不放在分发微服务中，而是由优惠券系统中的第三个功能微服务负责，即结算微服务**
   - **第三，需要知道，结算和核销是两个不同的概念。结算是计算利用优惠券可以优惠的金额，但并不是使用。这种场景发生在我们付款之前，付款之前，优惠券并未使用，但是，也会显示使用优惠券之后优惠的金额和实际需要结算的金额。而核销则是使用优惠券。所以，对于核销这种情况，需要把数据回写到数据库中**

   ***业务思想如下图所示***

   ![结算（核销）优惠券](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\结算（核销）优惠券.jpg)

### 1.5、优惠券结算微服务

#### 1.5.1、业务思想

##### 1.5.1.1、实现了什么样的功能，用到了什么样的技术和方案

1. **根据优惠券类型结算优惠券**

   **说明：**

   - **第一，我们在设计优惠券的时候，会对优惠券设置不同的分类，例如：满减类、折扣类，大家也可以自行扩展更多的分类**
   - **第二，由于优惠券种类的不同，自然会有不同的结算方式，或者说结算的算法。例如，满减券是根据满多少金额减去多少金额，而折扣券是直接打一定的折扣等等。另外，更复杂的情况是优惠券之间可以组合。例如满减和折扣组合，先去满减，再去打一定的折扣。需要注意，由于优惠券种类比较多，如果枚举出所有的组合，将会有巨大的工作量。所以，我在课程中，给出了一个组合优惠券的结算过程，其他的组合方式，大家可以按照我的实现方式自行修改，这个过程也并不会很复杂**

   ***业务思想如下图所示***

   ![结算微服务业务思想](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\结算微服务业务思想.jpg)



### 1.6、权限系统

#### 1.6.1、权限系统的核心思想

​	**用户：**权限是针对不同的用户设定不同的访问范围

​	**可读/可写：**权限是针对不同用户对某个接口有可读、可写权限

​	**接口（controller）：**权限是针对对外服务的接口的，即controller

#### 1.6.2、权限系统的工作方式

<img src="D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\image-20210724170945184.png" alt="image-20210724170945184" style="zoom:50%;" />

#### 1.6.3、权限系统的实现

<img src="D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\image-20210724171159372.png" alt="image-20210724171159372" style="zoom:50%;" />

#### 1.6.4、权限系统的数据表

- **用户角色表（coupon_role）**

  |   字段    |       含义       |
  | :-------: | :--------------: |
  |    id     | 自增主键，角色id |
  | role_name |     角色名称     |
  | role_tag  |   角色tag标识    |

- **路径信息表（coupon_path）**

  |     字段     |            含义             |
  | :----------: | :-------------------------: |
  |      id      |      自增主键，路径id       |
  | path_pattern |       路径模式（url）       |
  | http_method  | http请求类型（GET、POST等） |
  |  path_name   |          路径描述           |
  | service_name |          服务名称           |
  |   op_mode    |   操作类型（read/write）    |

- **角色路径映射表（coupon_role_path_mapping）**

  |  字段   |   含义   |
  | :-----: | :------: |
  |   id    | 自增主键 |
  | role_id |  角色id  |
  | path_id |  路径id  |

- **用户角色关系映射表（coupon_user_role_mapping）**

  |  字段   |   含义   |
  | :-----: | :------: |
  |   id    | 自增主键 |
  | user_id |  用户id  |
  | role_id |  角色id  |

#### 1.6.5、权限系统数据表工作关系

![image-20210724175153967](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\image-20210724175153967.png)

### 1.7、架构设计

#### 1.7.1、SpringCloud微服务组件架构

​		**这里主要是两个组件：Eureka和Zuul。客户端的请求入口是Zuul，也就是整个系统的网关服务。网关服务的最核心功能是能够根据请求做分发。把不同的请求分发到对应的微服务上去。Eureka Server是整个系统的注册中心，是SpringCloud服务治理的基础。不论是网关还是功能微服务，都需要把自己注册到Eureka Server上。各自在需要系统元信息的时候，再去询问Eureka Server去主动获取。**

![SpringCloud微服务组件架构](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\SpringCloud微服务组件架构.jpg)

#### 1.7.2、功能微服务架构设计

​		**结算服务是比较独立的。目前只是我们的优惠券分发服务在做结算时会使用到。但是，对于结算，可以设计的更加通用，不只是优惠券的结算，还可以扩展成商品的结算等等。所以，在实现上，我会把结算服务单独的作为一个微服务。模板服务和结算服务不依赖于其他的服务，而分发服务则会依赖它们两个。实现上，需要考虑调用方式和熔断降级策略。**

![功能微服务架构设计](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\功能微服务架构设计.jpg)

## 二、优惠券系统涉及的技术

​		**JDK1.8、Maven、SpringCloud(SpringBoot)、MySQL、Redis、Kafka**

### 2.1、Maven

​		**Maven基础：**1、POM代表对象模型。它是使用Maven工作时的基本组件，是一个xml文件。

​								2、它被放在工程根目录下，文件名为pom.xml

​								3、pom包含了关于工程和各种配置细节的信息，Maven使用这些信息构建工程

#### 2.1.1、坐标

| 节点       | 描述                                                         |
| ---------- | ------------------------------------------------------------ |
| groupId    | 这是工程组的标识。它在一个组织或者项目中通常是唯一的。例如，优惠券系统项目com.asan.coupon拥有所有的和优惠券相关的项目。(通常将域名或者项目名倒过来写) |
| artifactId | 这是工程的标识。它通常是工程的名称。例如，优惠券结算系统。groupId和artifactId一起定义了artifactId在仓库中的位置 |
| version    | 这是工程的版本号。在artifact的仓库中，它用来区分不同的版本。例如：com.asan.coupon:settlement:1.0 |

#### 2.1.2、Maven常用命令

| 常用命令     | 含义/功能                                    |
| ------------ | -------------------------------------------- |
| mvn -v       | 查看Maven的版本，也用来检查Maven是否安装成功 |
| mvn -compile | 编译，将java源文件编译成class文件            |
| mvn -test    | 执行test目录下的测试用例                     |
| mvn -package | 打包，将java工程打包成jar包                  |
| mvn -clean   | 清理环境，清除target文件夹                   |
| mvn -install | 安装，将当前项目安装到Maven的本地仓库中      |

注意：除了mvn -v可以在任意目录下执行外，其他的命令都要在pom文件的目录下执行（项目的根目录下）

在执行命令的时候如果不希望执行测试用例则可以在命令后追加 -Dmaven.test.skip=true -U 如：mvn -clean -Dmaven.test.skip=true -U

#### 2.1.3、Maven的相关特性

**传递依赖：**如果我们的项目引用了一个jar包，而该jar包又引用了其他jar包。那么，在默认情况下，项目编译的时候，Maven会把直接引用和间接引用的jar包都下载到本地（~/.m2/repository）。

**排除依赖：**如果我们只想下载直接引用的jar包，那么需要在pom.xml中做如下配置（给出需要排除的坐标）

```xml
<dependency>
	<groupId>org.apache.hbase</groupId>
    <artifactId>hbase</artifactId>
    <vsersion>0.94.17</vsersion>
    <exclusesions>  <!--在该标签下指定要排除的jar包 -->
        <exclusesion> <!--指定要排除的jar包 可以写多个exclusesion -->
            <groupId>commons-loggin</groupId> 
            <artifactId>commons-loggin</artifactId>
        </exclusesion>
    </exclusesions>
</dependency>
```

**依赖冲突:**

**说明：**若项目中多个jar同时引用了相同的jar时，会产生依赖冲突，但Maven采用了两种避免冲突的策略，因此在Maven中是不存在依赖冲突的。

**短路优先：**

本项目 -> A.jar ->B.jar ->X.jar

本项目 ->C.jar -X.jar

**声明优先：**

若引用路径长度相同时，在pom.xml中谁先被声明，就使用谁

**多模块项目/聚合**

**父模块pom文件的配置：**packaging类型必须是pom，因为不指定成pom会被默认为jar

```xml
<groupId>com.asan.study</groupId>
<artifactId>asan.study</artifactId>
<packging>pom</packging>
<vsersion>0.0.1-RELESE</vsersion>
```

**聚合子模块：**使用modules标签

```xml
<modules>
    <module>asan-common</module>
    <module>asan-template</module>
    <module>asan-settlement</module>
    <module>asan-distribution</module>
</modules>
```

### 2.2、Spring Boot相关知识

#### 2.2.1、Spring Boot自动配置原理

​		**三个重要注解：**		

​		![springboot自动配置原理，启动类注解](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\springboot自动配置原理，启动类注解.png)

- **自动配置就是基于三个重要的注解实现的（实际就是 @SpringBootApplication 注解）**

  ```java
  // @SpringBootConfiguration：我们点进去以后可以发现底层是Configuration注解，其实就是支持JavaConfig的方式来进行配置(使用Configuration配置类等同于XML文件)
  // @EnableAutoConfiguration：这个注解用来开启自动配置，是自动配置实现的核心注解
  // @ComponentScan：这个注解，学过Spring的同学应该对它不会陌生，就是扫描注解，默认是扫描当前类下的package。将@Controller/@Service/@Component/@Repository等注解加载到IOC容器中
  @SpringBootConfiguration
  @EnableAutoConfiguration
  @ComponentScan
  public @interface SpringBootApplication {
  }
  ```

- **@EnableAutoConfiguration源码**

  ```java
  // @AutoConfigurationPackage：自动配置包
  // @Import：给IOC容器导入组件
  @AutoConfigurationPackage
  @Import(AutoConfigurationImportSelector.class)
  public @interface EnableAutoConfiguration {
  }
  ```

- **@AutoConfigurationPackage 源码**

  ```
  @Import(AutoConfigurationPackages.Registrar.class)
  public @interface AutoConfigurationPackage
  
  public void registerBeanDefinitions(AnnotationMetadata metadata,
                  BeanDefinitionRegistry registry) {
    register(registry, new PackageImport(metadata).getPackageName())
          }
  // 很容易可以看到，它的作用就是将主配置类(@SpringBootApplication)的所在包及其子包里边的组件扫描到Spring容器中
  ```

- **@Import(AutoConfigurationImportSelector.class) 源码**

  ```
  public String[] selectImports(AnnotationMetadata annotationMetadata) {
          if (!isEnabled(annotationMetadata)) {
              return NO_IMPORTS;
          }
          AutoConfigurationMetadata autoConfigurationMetadata = AutoConfigurationMetadataLoader
                  .loadMetadata(this.beanClassLoader);
          AutoConfigurationEntry autoConfigurationEntry = getAutoConfigurationEntry(
                  autoConfigurationMetadata, annotationMetadata);
  
  // 可以得到了很多配置信息
  protected AutoConfigurationEntry getAutoConfigurationEntry(...) {
      AnnotationAttributes attributes = getAttributes(annotationMetadata);
      List<String> configurations = getCandidateConfigurations(annotationMetadata, attributes);
  
  // 配置信息从这里来
  protected List<String> getCandidateConfigurations(...) {
      List<String> configurations = SpringFactoriesLoader.loadFactoryNames(...);
  
  // 配置加载的位置
  public static List<String> loadFactoryNames(...) {
      String factoryClassName = factoryClass.getName();
      return loadSpringFactories(classLoader)...;
  }
  
  private static Map<String, List<String>> loadSpringFactories(...) {
      Enumeration<URL> urls = (classLoader != null ?
          classLoader.getResources(FACTORIES_RESOURCE_LOCATION) :
          Properties properties = PropertiesLoaderUtils.loadProperties(resource);
          for (Map.Entry<?, ?> entry : properties.entrySet()) {
              result.add(factoryClassName, factoryName.trim());
  
  // 这个方法也就是自动配置的核心实现了，主要是三点内容：
  // FACTORIES_RESOURCE_LOCATION的值是META-INF/spring.factories
  // Spring启动的时候会扫描所有jar路径下的META-INF/spring.factories，将其文件包装成Properties对象
  // 从Properties对象获取到key值为EnableAutoConfiguration的数据，然后添加到容器里边。
  ```

  

#### 2.2.2、Spring Boot配置文件

- **同一个目录下的 application 和 bootstrap**
  - **bootstrap 优先级高于 application，优先被加载**
  - **bootstrap 用于应用程序上下文的引导阶段，由父 ApplicationContext 加载**
  - **bootstrap 是系统级别的配置（不变的参数），application 是应用级别的配置**

- **不同位置的配置文件加载顺序（优先级）**
  - **file：./config/ - 优先级最高（项目根路径下的 config）**
  - **file：./ - 优先级第二（项目根路径下）**
  - **classpath:/config/ - 优先级第三（项目 resources/config 下）**
  - **classpath:/ - 优先级第四（项目 resources 目录下）**
  - **高优先级覆盖低优先级相同配置、多个配置文件互补**



#### 2.2.3、定时任务

​	1、先在启动类上添加：@EnableScheduling注解，表示允许开启定时任务

​	2、在任何自己需要定时去执行的方法上添加：@Scheduled注解，可以在注解中配置cron表达式如：@Scheduled(cron = "0 0 1 * * ?")，表达式不懂写，可以在网上找在线的网站，根据自己的需求自动生成。

#### 2.2.4：异步任务

​	**通常代码都是顺序执行（一行一行的执行），这也就是同步调用。但是异步编程却没有这样的限制，代码执行并不是阻塞的。可以直接调用不用等待返回，而是在某一个想要获取结果的时间点再去获取结果。**

- **引入spring-boot-starter-web依赖**

- **在SpringBoot入口类上加上 @EnableAsync 注解，开启异步支持**

- **只需要在方法上加上 @Async 注解，则当前方法就是异步方法**

  **默认情况下的异步线程池配置使得线程不能被重用，每次调用异步方法都会新建一个线程，我们可以自己定义异步线程池来优化。**

#### 2.2.5开机启动

- **ApplicationRunner** 

```java
@Slf4j
@Component
public class BootApplicationRunner implements ApplicationRunner {
    @Override
    public void run(ApplicationArguments args) throws Exception {
        log.info("this is applicationRunner!!!");
    }
}
```

- **CommandLineRunner** 

```
@Slf4j
@Component
public class BootCommandlineRunner implements CommandLineRunner {
    @Override
    public void run(String... args) throws Exception {
        log.info("this is commandLineRunner!!!");
    }
}
```

这两种开机启动优先级一定是applicationRunner大于commendLineRunner的，但是优先级可调，只要在类上加一个@Order（n）即可，n越小，优先级越高。

#### **2.2.6、springboot Actuator监控**

​	微服务的特点决定了功能模块的部署是分布式的，大部分功能模块都是运行在不同的机器上，彼此通过服务调用进行交互，前后台的业务流会经过很多个微服务的处理和传递，出现了异常如何快速定位是哪个环节出现了问题？
​	在这种框架下，微服务的监控显得尤为重要。SpringBoot给我们提供了一个用于**监控的组件：Actuator**，它也是一个starter，方便在日常的开发、运行中对我们的微服务进行监控治理。

- **Actuator监控分类**
  - **应用配置类：可以查看应用在运行期的静态信息：例如自动配置信息、加载的 springbean 信息、yml 文件配置信息、环境信息、请求映射信息**
  - **度量指标类：主要是运行期的动态信息，例如堆栈、请求连、一些健康指标、metrics 信息等**
  - **操作控制类：主要是指 shutdown,用户可以发送一个请求将应用的监控功能关闭**

​	Actuator是Springboot提供的用来对应用系统进行自省和监控的功能模块，借助于Actuator开发者可以很方便地对应用系统某些监控指标进行查看、统计等。

​	**使用步骤：**

​			**1、添加依赖**

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
</dependencies>
```

​			**2、在配置文件中添加如下配置（可选）**

```yml
#actuator监控
management:
  endpoint:
  # 显示详情信息
    health:
      show-details: always
  endpoints:
    web:
      exposure:
        # 打开所有的监控端点
        include: "*"
```

​			**访问示例：**http://localhost:8081/asan-dev/actuator/health

| ID                 | 描述                                                         | 默认启用 |
| ------------------ | ------------------------------------------------------------ | -------- |
| `auditevents`      | 暴露当前应用程序的审计事件信息。                             | 是       |
| `beans`            | 显示应用程序中所有 Spring bean 的完整列表。                  | 是       |
| `caches`           | 暴露可用的缓存。                                             | 是       |
| `conditions`       | 显示在配置和自动配置类上评估的条件以及它们匹配或不匹配的原因。 | 是       |
| `configprops`      | 显示所有 `@ConfigurationProperties` 的校对清单。             | 是       |
| `env`              | 暴露 Spring `ConfigurableEnvironment` 中的属性。             | 是       |
| `flyway`           | 显示已应用的 Flyway 数据库迁移。                             | 是       |
| `health`           | 显示应用程序健康信息                                         | 是       |
| `httptrace`        | 显示 HTTP 追踪信息（默认情况下，最后 100 个 HTTP 请求/响应交换）。 | 是       |
| `info`             | 显示应用程序信息。                                           | 是       |
| `integrationgraph` | 显示 Spring Integration 图。                                 | 是       |
| `loggers`          | 显示和修改应用程序中日志记录器的配置。                       | 是       |
| `liquibase`        | 显示已应用的 Liquibase 数据库迁移。                          | 是       |
| `metrics`          | 显示当前应用程序的指标度量信息。                             | 是       |
| `mappings`         | 显示所有 `@RequestMapping` 路径的整理清单。                  | 是       |
| `scheduledtasks`   | 显示应用程序中的调度任务。                                   | 是       |
| `sessions`         | 允许从 Spring Session 支持的会话存储中检索和删除用户会话。当使用 Spring Session 的响应式 Web 应用程序支持时不可用。 | 是       |
| `shutdown`         | 正常关闭应用程序。                                           | 否       |
| `threaddump`       | 执行线程 dump。                                              | 是       |

​			**3、实现自定义端点**

```java
-----------------------------------------步骤1：--------------------------------------------------
/**
 * @author Asan
 * @date 2020/1/2 9:56
 * 自定义事件端点
 * 端点访问地址127.0.0.1:8080/actuator/datetime
 */
@Endpoint(id = "datetime")
public class DateTimeEndPoint {

    private String format = "yyyy-MM-dd HH:mm:ss";

    /** @ReadOperation 用来显示监控指标*/
    @ReadOperation
    public Map<String, Object> info() {
        Map<String, Object> info = new HashMap<>();
        info.put("name","asan");
        info.put("age","18");
        info.put("datetime",new SimpleDateFormat(format).format(new Date()));
        return info;
    }

    /** 动态修改监控指标**/
    @WriteOperation
    public void setFormat(String format) {
        this.format = format;
    }


}
-----------------------------------------步骤2：--------------------------------------------------
/**
 * @author Asan
 * @date 2020/1/2 10:20
 * @ConditionalOnMissingBean bean缺少时就注入bean
 * @ConditionalOnEnabledEndpoint 当监控的这个端点被开启时，才将该监控端点注入到应用程序中
 * 自定义的端点配置类
 */
@Configuration
public class DateTimeEndPointConfig {

    @Bean
    @ConditionalOnMissingBean
    public DateTimeEndPoint dateTimeEndPoint() {
        return new DateTimeEndPoint();
    }

    // 显示HTTP足迹，最近100个HTTP request/repsponse
    @Bean
    @ConditionalOnMissingBean(HttpTraceRepository.class)
    public HttpTraceRepository httpTraceRepository() {
        return new InMemoryHttpTraceRepository();
    }
}
```

#### Jackson 的使用技巧

**通常在项目中处理JSON一般用的都是阿里巴巴的fastjson， 后来发现使用Spring Boot内置的Jackson来完成JSON的序列化和反序列化操作也是非常方便的。**

- **@JsonProperty，作用在属性上，用来为JSON Key指定一个别名**
- **@Jsonlgnore，作用在属性上，用来忽略此属性**
- **@JsonIgnoreProperties，忽略一组属性，作用于类上**
- **@JsonFormat，用于日期格式化**
- **Jackson通过使用ObjectMapper的writeValueAsString方法将Java对象序列化为JSON格式字符串**
- **反序列化使用 ObjectMapper 的 readValue**

### 2.3、Spring Cloud相关知识

**Spring Cloud常用组件：注册中心Eureka、网关Zuul、微服务调用Feign（Ribbon）、断路器Hystrix**

#### 2.3.1**、Spring Cloud Eureka**

- **Eureka包含两个组件：Eureka Server和Eureka Client**

  在ConcurrentHashMap中保存了Eureka的元信息，它的key存储的是**应用的名称**（每个微服务都是一个应用，一个应用可以包含多个实例），第二层hashmap中的key是实例（部署的应用）的名称，value是实例的信息（ip地址、端口等等），基本组件图如下所示：

  

  ![Eureka基本组件图](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\Eureka基本组件图.png)

- **核心功能**

  - **Service Registry（服务注册）**
  - **Service Discovery（服务发现）**

- **Eureka 由三个角色组成**

  - **Eureka Server，提供服务注册与发现**
  - **Service Provider，服务提供方，将自身服务注册到 Eureka Server 上，从而让 Eureka Server 持有服务的元信息，让其他的服务消费方能够找到当前服务**
  - **Service Consumer，服务消费方，从 Eureka Server 上获取注册服务列表，从而能够消费服务**
  - **Service Provider/Consumer 相对于 Server，都叫做 Eureka Client**

- **Eureka 的基本架构如下图所示**

  ![eureka基本架构](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\eureka基本架构.jpg)

​		

- **Eureka Server 的高可用**

  **问题说明：**单节点的 Eureka Server 虽然能够实现基础功能，但是存在单点故障的问题，不能实现高可用。因为 Eureka Server 中存储了整个系统中所有的微服务的元数据信息，单节点一旦挂了，所有的服务信息都会丢失，造成整个系统的瘫痪。

  **解决办法：**搭建 Eureka Server 集群，让各个 Server 节点之间互相注册，从而实现微服务元数据的复制/备份，即使单个节点失效，其他的 Server 节点仍可以继续提供服务

- **Eureka Server 集群架构如下图所示**

  ![Eureka Server 集群架构](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\Eureka Server 集群架构.jpg)

- **基本配置**

  ```yml
  eureka:
    instance:
      #服务注册中心实例的主机名
      hostname: localhost
    client:
      #表示是否从Eureka Server 获取注册信息，默认是true 如果这是一个单节点的 Eureka Server
      #不需要同步其他节点的数据，设置为false
      fetch-registry: false
      #是否将自己注册到Eureka Server ,默认是true 由于当前应用是单节点的Eureka Server
      #需要设置为false
      register-with-eureka: false
      #设置 Eureka Server 所在地址，查询服务和注册服务都需要依赖这个地址
      service-url:
        defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/
  ```

- **Eureka的自我保护机制**

  Eureka服务端会检查最近15分钟内所有Eureka 实例正常心跳占比，如果低于85%就会触发自我保护机制。触发了保护机制，Eureka将暂时把这些失效的服务保护起来，不让其过期，但这些服务也并不是永远不会过期。Eureka在启动完成后，每隔60秒会检查一次服务健康状态，如果这些被保护起来失效的服务过一段时间后（默认90秒）还是没有恢复，就会把这些服务剔除。如果在此期间服务恢复了并且实例心跳占比高于85%时，就会自动关闭自我保护机制。

- **为什么会有自我保护机制**

  Eureka服务端为了防止Eureka客户端本身是可以正常访问的，但是由于网路通信故障等原因，造成Eureka服务端失去于客户端的连接，从而形成的不可用。

  因为网络通信是可能恢复的，但是Eureka客户端只会在启动时才去服务端注册。如果因为网络的原因而剔除了客户端，将造成客户端无法再注册到服务端。

- **自我保护的相关说明**

  **自我保护模式被激活的条件是：**在 1 分钟后，`Renews (last min) < Renews threshold`

  **这两个参数的意思：**

  - `Renews threshold`：**Eureka Server 期望每分钟收到客户端实例续约的总数**。
  - `Renews (last min)`：**Eureka Server 最后 1 分钟收到客户端实例续约的总数**。

  **下面说下`Renews threshold`和`Renews threshold`具体计算方式。**

  **Renews threshold 计算代码：**

  ```java
  // 开启eureka自我注册时：
  this.expectedNumberOfRenewsPerMin = count * 2;
  // 不开启eureka自我注册时：
  this.expectedNumberOfRenewsPerMin = (count+1) * 2;
  this.numberOfRenewsPerMinThreshold = (int) (this.expectedNumberOfRenewsPerMin * serverConfig.getRenewalPercentThreshold());
  ```

  `count`表示服务的数量，如果 Eureka Server 开启自注册模式，也算一个服务，比如优惠券系统，`count`的值就是 4（3 个功能服务 + 1个网关服务），`serverConfig.getRenewalPercentThreshold()`默认是 0.85（可以通过`eureka.server.renewal-percent-threshold`配置）。

  所以，根据上面的分析，我们可以计算出`Renews threshold`的值：`(int)((4+1) * 2 * 0.85) = (int)8.5 = 8`。

  `Renews (last min)`计算方式：`count * 2`，数值 2 表示每 30 秒 1 个心跳，每分钟 2 个心跳的固定频率因子，所以具体值为：`4 * 2 = 8`。

  **如果在 1 分钟后，`Renews (last min) < Renews threshold`就会开启自我保护机制。**

  **解决方式有三种：**

  - 关闭自我保护模式（`eureka.server.enable-self-preservation`设为`false`），**不推荐**。

  - 降低`renewalPercentThreshold`的比例（`eureka.server.renewal-percent-threshold`设置为`0.5`以下，比如`0.45`），**不推荐**。

  - 部署多个 Eureka Server 并开启其客户端行为（`eureka.client.register-with-eureka`不要设为`false`，默认为`true`），**推荐**。

    

  Eureka 的自我保护模式是有意义的，该模式被激活后，它不会从注册列表中剔除因长时间没收到心跳导致租期过期的服务，而是等待修复，直到心跳恢复正常之后，它自动退出自我保护模式。这种模式旨在避免因网络分区故障导致服务不可用的问题。例如，两个客户端实例 C1 和 C2 的连通性是良好的，但是由于网络故障，C2 未能及时向 Eureka 发送心跳续约，这时候 Eureka 不能简单的将 C2 从注册表中剔除。因为如果剔除了，C1 就无法从 Eureka 服务器中获取 C2 注册的服务，但是这时候 C2 服务是可用的。

#### 2.3.2、SpringCloud Zuul

- **Zuul 的介绍**:

在介绍 Zuul 可以提供的功能之前，先考虑一个问题：微服务系统中往往包含很多个功能不同的子系统或微服务，那么，外部应用怎样去访问各种各样的微服务呢？这也是 Zuul 所要解决的一个主要问题。

在微服务架构中，后端服务往往不直接开放给调用端，而是通过一个服务网关根据请求的url，路由到相应的服务，即实现请求转发，如下图所示：

![zuul路由转发](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\zuul路由转发.jpg)

- **zuul是一个API Gateway服务器，本质上是一个Web Servlet应用，zuul提供了动态路由、监控等服务，这些功能实现的核心是一系列的filters，如下图所示：**

  - **pre：**在请求被路由之前调用

  - **route：**在路由请求时被调用

  - **post：**在 route 和 error 过滤器之后被调用****

  - **error：**处理请求时发生错误时被调用****

![zuul的filter](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\zuul的filter.png)

- 自定义Zuul过滤器需要继承ZuulFilter，并实现四个抽象方法
  - filterType：对应Zuul生命周期的四个阶段：pre、post、route和error
  - filterOrder：过滤器的优先级，数字越小，优先级越高
  - shouldFilter：方法返回boolean类型，true时表示是否执行该过滤器的run方法，false则表示不执行
  - run：过滤器的过滤逻辑

**pom 文件的依赖**

```xml
<!--
    Eureka 客户端, 客户端向 Eureka Server 注册的时候会提供一系列的元数据信息, 例如: 主机, 端口, 健康检查url等
    Eureka Server 接受每个客户端发送的心跳信息, 如果在某个配置的超时时间内未接收到心跳信息, 实例会被从注册列表中移除
-->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
<!-- 服务网关 -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-zuul</artifactId>
</dependency>
```

#### 2.3.3 Spring Cloud Ribbon和Feign

**Ribbon和Feign存在的目的是什么？**

- **Ribbon**

  包括了两部分：负载均衡算法(最小请求数、**轮询**(ribbon使用轮询)、随机) + app_name 转具体的ip : port

  ![ribbon-服务间调用起到的作用](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\ribbon-服务间调用起到的作用.png)

- **Feign**

  **feign依赖于ribbon，是一款客户端http调用组件，用于简化Rest接口的调用操作（微服务之间的调用操作）**

  **使用feign只需要定义接口，并在接口上添加注解，消费者通过调用接口的形式进行服务消费**

  - **feign整合了hystrix，我们在使用的时候可以定义一些降级策略**（当调用的服务不可用时，返回预先设定的结果或者默认值）

![feign在服务间的作用](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\feign在服务间的作用.png)

#### 2.3.4 Spring Cloud Hystrix

- **服务雪崩是熔断器解决的最核心问题，服务雪崩如下图所示：**

![服务雪崩](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\服务雪崩.png)

- **Hystrix的三个特性：断路器机制、Fallback、资源隔离**

  **断路器机制：**当Hystrix Command请求后端服务失败数量超过一个阈值比例，断路器就会切换到开路状态

  **Fallback：**降级回滚策略

  **资源隔离：**不同的微服务调用使用不同的线程池来管理

  ![hystrix资源隔离](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\hystrix资源隔离.png)

### 2.4、Redis

#### 2.4.1、支持的数据类型（常用的5种）

- **String**：是Redis最基本的类型，由于是二进制存储，所以，它可以包含任何数据。单个value的最大上限是1G。理论上来说，我们在使用Redis的时候，可以仅仅使用String来完成任何操作，甚至有些工程就是这样做的。但是，这样一定会失去一些便利性与性能。我们应该只用String去存储一些独立的内容，即Redis中的多个String不应该有关联关系。
- **List**：列表，也可以理解为队列，用于存储序列集合。List不要求元素唯一。适合存储一系列有顺序要求的数据。Redis中的List其实是一个双向链表实现的，通过push、pop操作从链表的头部或者尾部添加删除数据。所以，可以把它当作栈，也可以当做队列。
- **Hash**：在redis中叫做字典，用于存储多个kv数据，且这些kv数据是属于一类的。例如：hash类型常常被用于存储一个人的信息，可以有姓名、年龄、性别等等。我们在使用Hash类型的时候，可以把它想象成Java中的HashMap去使用，用于存储比较复杂的数据结构。
- **Set**：无序的方式存储多个不同的元素，对元素可以进行快速的添加、查找和删除。相同的元素只算一个，且可以包含2的32次方减1个元素。所以，在容量上，几乎不需要去考虑溢出的问题。set集合类型除了基本的添加删除操作，其他有用的操作还包含集合的取并集，交集，差集。最后，就是需要注意，set中的每个元素不能是重复的。
- **SortedSet**：它与Set类型很像，也是String类型元素的集合。不同的是每个元素都关联一个浮点数类型的权重值。通过权重值可以有序（数字顺序）的获取集合中的元素。如果两个元素的权重值是一样的，那就按照元素的字节顺序排列先后。SortedSet最常应用的场景是排行榜这类应用。例如，SortedSet中存储系统中的用户，并且把每个用户的积分设置为权重值。按照自定义的顺序排列，就得到了用户排行榜。

#### 2.4.2、Redis的特性

​		Redis的所有操作都是原子的

​		Redis可以对key设置过期时间（定时删除：主动删除，通过设置定时器去删除key，减轻内存压力，但消耗cpu资源、**惰性删除**:被动		删除，在使用时才去检查key是否过期，过期才会删除，减少cpu资源的消耗，但是占用内存，**定期删除**：和定时删除同理，也是需		要设定日期，主动删除key）

​		**Redis支持两种持久化方式**（以文件的形式将数据保存在磁盘中，服务器重启时，将文件读到内存中）：

​				**RDB（快照、默认）**：将服务器上所有的数据保存到磁盘中，数据量大不适用

​				**AOF**：将用户执行的每一个写命令（增删改）备份到文件中，还原时，只需执行写指令即可

​		两者的区别：RDB保存的是数据，AOF保存的是命令；在恢复数据时，RDB要比AOF快很多，但是备份的时间间隔比较长，会丢失							数据，因此在企业级开发中，一般都是要AOF。

​		**Redis速度快的原因**

​		**完全基于内存**

​		**数据结构简单**

​		**单线程**：避免了不必要的上下文切换和竞争条件，	不用去考虑各种锁的问题，不存在						加锁释放锁操作，没有因为可						能出现死锁而导致的性能消耗

​		**多路IO复用模型**

​        

#### 2.4.3、Redis的IO模型

​		先介绍一下阻塞模型和多路复用模型

​		**1、BlockingI/O**

​		阻塞模型的特点：当read/write对某一个文件描述符（FD：客户端）进行读写时，如果当前的FD不可读或不可写，则服务阻塞

![IO阻塞模型](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\IO阻塞模型.png)

​		**2、I/O多路复用**

​			多路复用模型的特点：同时监控（select/epoll两种函数）多个文件描述符（客户端）的可读可写情况，当其中的某些文件描述符可读或可写时，就返回可读以及可写的文件描述符（个数）

​		![IO多路复用模型](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\IO多路复用模型.png)

​	**3、Redis的I/O模型**

​		**多路**-指的是多个socket连接，**复用**-指的是复用一个线程。多路复用主要有三种技术：select，poll，epoll。epoll是最新的也是目前最好的多路复用技术。

​		**多路复用主要的三种技术理解：**

​		**1、select：**就是轮询，在Linux上限制个数一般为1024个

![redis-io多路复用之select函数执行过程](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\redis-io多路复用之select函数执行过程.jpg)

​		**流程：**

	1. 用户线程调用select，将fd_set从用户空间拷贝到内核空间
	2.内核在内核空间对fd_set遍历一遍，检查是否有就绪的socket描述符，如果没有的话，就会进入休眠，直到有就绪的socket描述符
	3. 内核返回select的结果给用户线程，即就绪的文件描述符数量
	4. 用户拿到就绪文件描述符数量后，再次对fd_set进行遍历，找出就绪的文件描述符
	5. 用户线程对就绪的文件描述符进行读写操作

​		

- 优点

  1. 所有平台都支持，良好的跨平台性

- 缺点

  1. 每次调用select，都需要将fd_set从用户空间拷贝到内核空间，当fd很多时，这个开销很大
  2. 最大连接数（支持的最大文件描述符数量）有限制，一般为1024
  3. 每次有活跃的socket描述符时，都需要遍历一次fd_set，造成大量的时间开销，时间复杂度是O(n)
  4. 将fd_set从用户空间拷贝到内核空间，内核空间也需要对fd_set遍历一遍

  **poll：**解决了select的个数限制，但是依然是轮询，和select类似

  ​		**与select的异同点**

  ​		**相同点：**

  ```
  1.内核线程都需要遍历文件描述符，并且当内核返回就绪的文件描述符数量后，还需要遍历一次找出就绪的文件描述符
  2. 需要将文件描述符数组或链表从用户空间拷贝到内核空间
  3. 性能开销会随文件描述符的数量而线性增大
  ```

  ​		**不同点：**

  ```
  1. select存储的数据结构是文件描述符数组，poll采用链表
  2. select有最大连接数限制，poll没有最大限制，因为poll采用链表存储
  ```

  ​		**执行过程（基本与select类似）**

  ```
  1. 用户线程调用poll系统调用，并将文件描述符链表拷贝到内核空间
  2. 内核对文件描述符遍历一遍，如果没有就绪的描述符，则内核开始休眠，直到有就绪的文件描述符
  3. 返回给用户线程就绪的文件描述符数量
  4. 用户线程再遍历一次文件描述符链表，找出就绪的文件描述符
  5. 用户线程对就绪的文件描述符进行读写操作
  ```

​		**epoll：**解决了个数的限制，同时解决了轮询的方式

​				**核心点：**

```
epoll_create创建eventpoll对象（红黑树，双链表）
一棵红黑树，存储监听的所有文件描述符，并且通过epoll_ctl将文件描述符添加、删除到红黑树
一个双链表，存储就绪的文件描述符列表，epoll_wait调用时，检测此链表中是否有数据，有的话直接返回
所有添加到eventpoll中的事件都与设备驱动程序建立回调关系
```

​				**缺点：**只能在linux下

​				**优点：**

```
时间复杂度为O(1)，当有事件就绪时，epoll_wait只需要检测就绪链表中有没有数据，如果有的话就直接返回
不需要从用户空间到内核空间频繁拷贝文件描述符集合，使用了内存映射(mmap)技术
当有就绪事件发生时采用回调的形式通知用户线程
```

​				**select、poll、epoll的区别：**	

|                            | select                                               | poll                                               | epoll                                                        |
| -------------------------- | ---------------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------ |
| 底层数据结构               | **数组**存储文件描述符                               | **链表**存储文件描述符                             | **红黑树**存储监控的文件描述符，**双链表**存储就绪的文件描述符 |
| 如何从fd数据中获取就绪的fd | 遍历fd_set                                           | 遍历链表                                           | 回调                                                         |
| 时间复杂度                 | 获得就绪的文件描述符需要遍历fd数组，O(n)             | 获得就绪的文件描述符需要遍历fd链表，O(n)           | 当有就绪事件时，系统注册的回调函数就会被调用，将就绪的fd放入到就绪链表中。O(1) |
| FD数据拷贝                 | 每次调用select，需要将fd数据从用户空间拷贝到内核空间 | 每次调用poll，需要将fd数据从用户空间拷贝到内核空间 | 使用内存映射(mmap)，不需要从用户空间频繁拷贝fd数据到内核空间 |
| 最大连接数                 | 有限制，一般为1024                                   | 无限制                                             | 无限制                                                       |

关于I/O多路复用(又被称为“事件驱动”)，首先要理解的是，操作系统为你提供了一个功能，当你的某个socket可读或者可写的时候，它可以给你一个通知。这样当配合非阻塞的socket使用时，只有当系统通知我哪个描述符可读了，我才去执行read操作，可以保证每次read都能读到有效数据而不做纯返回-1和EAGAIN的无用功，写操作类似。

​		操作系统的这个功能是通过select/poll/epoll/kqueue之类的系统调用函数来实现，这些函数都可以同时监视多个描述符的读写就绪状况，这样，多个描述符的I/O操作都能在一个线程内并发交替地顺序完成，这就叫I/O多路复用，这里的“多路”指的是多个网络连接，“复用”指的是复用同一个Redis处理线程。

​	![redis的io模型](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\redis的io模型.png)

#### 2.4.4、使用缓存时需要注意的问题

​	**缓存穿透和缓存雪崩的问题**

​		1、**缓存穿透**是指查询一个不存在的数据，但是由于cache不命中，又需要去DB中查询，造成性能下降

​	  	**解决方法: **给没有命中的key设定，“没有实际意义的空值”

​		2、**缓存血崩**是指cache设置了相同的过期时间，导致cache在同一时间失效，请求全部转发到DB，DB的瞬时压力过大，造成血崩

​		**解决方法：**给key设定不同的（随机的）过期时间

### 2.5、MySQL

#### 2.5.1、MySQL索引 B树和B+树

​		**B树**是一种多路平衡查找树，B是平衡的意思，即Balance，m阶（m>=2）的B树有以下特性：

​		①树中的每个节点最多有m个子节点

​		②除了根节点和子节点之外，其他每个节点至少有m/2个子节点

​		③所有的叶子节点都在同一层

​		④节点中关键字的顺序按照升序排列

![mysql索引B树](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\mysql索引B树.png)

​		**B+树**是B树的变体，同样是多路平衡查找树，它与B树主要的不同是：

​		①非叶子节点不存储数据，只存储索引

​		②叶子节点包含了全部的关键信息，且叶子节点按照关键字顺序相互连接

![mysql索引B+树](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\mysql索引B+树.png)

#### 2.5.2、聚簇索引

​		**聚簇索引的含义：**每个InnoDB的表都拥有一个索引，称之为聚簇索引，此索引宗存储着**行记录**，一般来说，聚簇索引是根据主键生成的。

​		**局促索引的创建规则**	

| 条件                                   | 规则                                             |
| -------------------------------------- | ------------------------------------------------ |
| 显示的定义了主键                       | InnoDB会利用主键来生成其聚簇索引                 |
| 没有定义主键                           | InnoDB会**选择一个非空的唯一索引**来创建聚簇索引 |
| 没有定义主键且所有列都不满足主键的条件 | InnoDB会隐式创建一个自增的列来作为聚簇索引       |

​		对于选择唯一索引的顺序是按照定义唯一索引的顺序，而非表中的顺序；

​		选中的唯一索引字段会充当为主键，或者InnoDB隐式创建的自增列也可以看做主键。

#### 2.5.3、辅助索引

​		**辅助索引的含义：**除了聚簇索引职位的索引都可以称之为辅助索引，与聚簇索引的区别在于辅助索引的叶子节点中存放的是**主键的键值**。

​		**辅助索引的两次查找行记录**

​		![mysql辅助索引两次查找行记录](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\mysql辅助索引两次查找行记录.png)

#### 2.5.4、常见的索引类型

| 索引类型             | 索引解释                                                     |
| -------------------- | ------------------------------------------------------------ |
| 主键索引（聚簇索引） | primary key，要求关键字不能重复，也不能是null，同时会增加主键约束 |
| 唯一索引             | unique index，要求关键字不能重复，同时增加唯一性约束         |
| 单列索引             | index，对关键字没有要求，在单列上设计索引                    |
| 多列索引             | index，对关键字没有要求，在多列上设计索引，需要考虑索引顺序  |



### 2.6、Kafka

​		**kafka相关术语**

| 术语      | 描述                                                         |
| --------- | ------------------------------------------------------------ |
| producer  | 消息生成者，负责发送指定topic中。broker接收到生产者发送的消息后，broker将该消息追加到当前用于追加数据的partition文件中。生产者发送的消息，存储到一个partition中，生产者也可以指定数据存储的partition |
| topic     | 每条发送到broker的消息都有一个类别，这个类别称为topic。如果把kafka看做数据库，topic可以理解为数据库中的一张表，topic的名字即为表名 |
| partition | 分区，一个topic的消息实际上由多个队列存储的，一个队列在kafka上称为一个分区 |
| brokers   | 一台kafka服务器就是一个broker。一个集群由多个broker组成。一个broker可以容纳多个topic |
| consumer  | 消息读取客户端，通过订阅一组topic的消息从broker拉取消息。    |
| groups    | 每个consumer都会属于一个消费者组，具有相同的group.id的消费客户端属于同一个消费者。通过设置一个消息消费者group.id是否相同可以分为单播消费（集群消费）或广播消费。 |
| offset    | 偏移量。kafka为每条在分区的消息保存一个偏移量offset，这也是消费者在分区的位置。比如一个偏移量是5的消费者，表示已经消费了从0-4偏移量的消息，下一个要消费的消息的偏移量是5。 |

![kafka术语](D:\typora\workspace\优惠券系统\优惠券微服务系统笔记.assets\kafka术语.png)				





## 三、优惠券系统的编码实现

### 3.1、微服务通用模块的说明

- **一个大的业务系统拆分为多个小的功能微服务，必然会存在着一些代码在多个微服务中都会用到。这类代码我们称之为通用代码或者基础代码，通常，我们会把它们定义在一个（或者多个） xxx-common 包中（jar），让其他的微服务去依赖它。**

- **设计思想与实现的功能**

  - #### 设计思想

    - **通用的代码、配置不应该散落在各个业务模块中，不利于维护与更新**
    - **一个大的系统，响应对象需要统一外层格式**
    - **各种业务设计与实现，可能会抛出各种各样的异常，异常信息的收集也应该做到统一**

- **实现难点与不易理解的知识点说明**

  - **统一异常需要注意对两个注解的理解**

    ```java
    /**
     * <h1>全局异常处理</h1>
     * RestControllerAdvice: 组合注解, ControllerAdvice + ResponseBody, 是对 RestController 的功能增强
     * Created by Qinyi.
     */
    @RestControllerAdvice
    public class GlobalExceptionAdvice {
    
        /**
         * <h2>对 CouponException 进行统一处理</h2>
         * ExceptionHandler: 可以对指定的异常进行拦截
         * */
        @ExceptionHandler(value = CouponException.class)
        public CommonResponse<String> handlerAdException(HttpServletRequest req,
                                                         CouponException ex) {
            // 统一异常接口的响应
            // 优化: 定义不同类型的异常枚举(异常码和异常信息)
            CommonResponse<String> response = new CommonResponse<>(-1,
                    "business error");
            response.setData(ex.getMessage());
            return response;
        }
    }
    ```

  - **统一响应需要注意对特殊情况（不需要统一响应的接口）的考虑**

    ```java
    /**
     * <h1>忽略统一响应注解定义</h1>
     * 可以应用到类上，也可以应用到方法上
     * Created by Qinyi.
     */
    @Target({ElementType.TYPE, ElementType.METHOD})
    @Retention(RetentionPolicy.RUNTIME)
    public @interface IgnoreResponseAdvice {
    }
    ```

    ```java
    /**
    * <h2>判断是否需要对响应进行处理</h2>
    * @return false: 不需要处理; true: 需要处理
    * */
    @Override
    @SuppressWarnings("all")
    public boolean supports(MethodParameter methodParameter,
                            Class<? extends HttpMessageConverter<?>> aClass) {
    
        // 如果当前方法所在的类标识了 IgnoreResponseAdvice 注解, 则不需要处理
        if (methodParameter.getDeclaringClass().isAnnotationPresent(
                IgnoreResponseAdvice.class
        )) {
            return false;
        }
    
        // 如果当前方法标识了 IgnoreResponseAdvice 注解, 则不需要处理
        if (methodParameter.getMethod().isAnnotationPresent(
                IgnoreResponseAdvice.class
        )) {
            return false;
        }
    
        // 对响应进行处理, 执行 beforeBodyWrite 方法
        return true;
    }
    ```

### 3.2、Ribbon

​		**Ribbon 是 Netflix 发布的开源项目，主要功能是提供客户端的软件负载均衡算法。Ribbon 客户端组件提供一系列完善的配置项如连接超时，重试等。简单的说，就是在配置文件中列出 Load Balancer 后面所有的机器，Ribbon 会自动的帮助你基于某种规则（如简单轮询，随机连接等）去连接这些机器。我们也很容易使用 Ribbon 实现自定义的负载均衡算法。简单地说，Ribbon 是一个客户端负载均衡器。**

**Ribbon 工作时分为两步：**

- **第一步先选择 Eureka Server, 它优先选择在同一个 Zone 且负载较少的 Server**
- **第二步再根据用户指定的策略，从 Server 取到的服务注册列表中选择一个地址**
- **Feign**

### 3.3、Feign-->微服务之间的调用实现

​		**Feign 是一个声明式的 web service 客户端，它使得编写 web service 客户端更为容易。创建接口，为接口添加注解，即可使用 Feign。Feign 可以使用 Feign 注解或者 JAX-RS 注解，还支持热插拔的编码器和解码器。Spring Cloud 为 Feign 添加了 Spring MVC 的注解支持，并整合了 Ribbon 和 Eureka 来为使用 Feign 时提供负载均衡。**

​		Feign的使用比较简单，比如在本系统中的“分发微服务”模块中需要调用“模板微服务”中的服务接口，此时我们只需要创建一个接口Interface，并在接口类上面使用**@FeignClient**注解将其标识为Feign客户端，再将需要用到的服务接口都写在这个接口中（方便统一管理），在这些调用的服务接口方法上使用Rest接口的方式去指定接口路径即可（类似对controller层的调用），实现代码参考：

```java
/**
 * <h1>优惠券模板微服务 Feign 接口定义</h1>
 * @author Asan
 * 使用Feign注解标注当前定义一个Feign客户端  是springcloud的一个微服务组件，负责微服务之间的调用
 * value 声明 "eureka-client-coupon-template" 指定想要调用的微服务名称
 * fallback 定义降级策略Hystrix
 */
@FeignClient(value = "eureka-client-coupon-template",
        fallback = TemplateClientHystrix.class)
public interface TemplateClient {

    /**
     * <h2>查找所有可用的优惠券模板</h2>
     * */
    @RequestMapping(value = "/coupon-template/template/sdk/all",
            method = RequestMethod.GET)
    CommonResponse<List<CouponTemplateSDK>> findAllUsableTemplate();

    /**
     * <h2>获取模板 ids 到 CouponTemplateSDK 的映射</h2>
     * */
    @RequestMapping(value = "/coupon-template/template/sdk/infos",
            method = RequestMethod.GET)
    CommonResponse<Map<Integer, CouponTemplateSDK>> findIds2TemplateSDK(
            @RequestParam("ids") Collection<Integer> ids
    );
}
```

### 3.4、Hystrix-->熔断降级策略实现

​		**Hystrix 熔断器，容错管理工具，旨在通过熔断机制控制服务和第三方库的节点，从而对延迟和故障提供更强大的容错能力。在 Spring Cloud Hystrix 中实现了线程隔离、断路器等一系列的服务保护功能。它也是基于 Netflix 的开源框架 Hystrix 实现的，该框架目标在于通过控制那些访问远程系统、服务和第三方库的节点，从而对延迟和故障提供更强大的容错能力。Hystrix 具备了服务降级、服务熔断、线程隔离、请求缓存、请求合并以及服务监控等强大功能。**

​		**系统中同样使用了 Hystrix 来实现微服务的熔断降级，例如，对于模板微服务**

```java
/**
 * <h1>优惠券模板 Feign 接口的熔断降级策略</h1>
 * Hystrix 中需要实现Feign Cline中定义的所有方法（方法签名一定要保证完全一致），所有最简单的办法是实现Feign接口
 * @author Asan
 */
@Slf4j
@Component
public class TemplateClientHystrix implements TemplateClient {

    /**
     * <h2>查找所有可用的优惠券模板</h2>
     * 自定义熔断降级策略，这里只做两件事：
     * 1、打印错误日志，记录调用异常
     * 2、返回兜底数据，空列表
     */
    @Override
    public CommonResponse<List<CouponTemplateSDK>> findAllUsableTemplate() {

        log.error("[eureka-client-coupon-template] findAllUsableTemplate " +
                "request error");
        return new CommonResponse<>(
                -1,
                "[eureka-client-coupon-template] request error",
                Collections.emptyList()
        );
    }

    /**
     * <h2>获取模板 ids 到 CouponTemplateSDK 的映射</h2>
     * @param ids 优惠券模板 id
     */
    @Override
    public CommonResponse<Map<Integer, CouponTemplateSDK>>
    findIds2TemplateSDK(Collection<Integer> ids) {

        log.error("[eureka-client-coupon-template] findIds2TemplateSDK" +
                "request error");

        return new CommonResponse<>(
                -1,
                "[eureka-client-coupon-template] request error",
                new HashMap<>()
        );
    }
}
```

### 3.5、Redis在SpringBoot中的应用

**我在分发服务中使用的 Redis 客户端都是 StringRedisTemplate，它是最常用的 Redis 客户端，用于存取 key 和 value 都是字符串类型的数据。默认采用 String 的序列化策略（StringRedisSerializer），可以查看其源码如下：**

```java
public class StringRedisTemplate extends RedisTemplate<String, String> {

    /**
     * Constructs a new <code>StringRedisTemplate</code> instance. {@link #setConnectionFactory(RedisConnectionFactory)}
     * and {@link #afterPropertiesSet()} still need to be called.
     */
    public StringRedisTemplate() {
        RedisSerializer<String> stringSerializer = new StringRedisSerializer();
        setKeySerializer(stringSerializer);
        setValueSerializer(stringSerializer);
        setHashKeySerializer(stringSerializer);
        setHashValueSerializer(stringSerializer);
    }

  ...
}
```

**这里一定需要注意，不要去使用 RedisTemplate。因为在使用 RedisTemplate 时，通常需要自己去指定 key 和 value 的序列化器。如果没有指定，则使用默认的 JdkSerializationRedisSerializer（JDK 的序列化策略），这往往会使你得到不一样的数据缓存。可以查看其源码如下：**

```java
public class RedisTemplate<K, V> extends RedisAccessor implements RedisOperations<K, V>, BeanClassLoaderAware {

    ...

    @SuppressWarnings("rawtypes") private @Nullable RedisSerializer keySerializer = null;
    @SuppressWarnings("rawtypes") private @Nullable RedisSerializer valueSerializer = null;
    @SuppressWarnings("rawtypes") private @Nullable RedisSerializer hashKeySerializer = null;
    @SuppressWarnings("rawtypes") private @Nullable RedisSerializer hashValueSerializer = null;
    private RedisSerializer<String> stringSerializer = new StringRedisSerializer();

  ...

    @Override
    public void afterPropertiesSet() {

        super.afterPropertiesSet();

        boolean defaultUsed = false;

        if (defaultSerializer == null) {

            defaultSerializer = new JdkSerializationRedisSerializer(
                    classLoader != null ? classLoader : this.getClass().getClassLoader());
        }

        ...

        initialized = true;
}
```

**关于 Redis 在 SpringBoot 中的应用，这里做几点简单的总结：**

- **操作 Redis 的数据结构时，使用 opsForXXX，这里的 XXX 就对应到 Redis 提供的数据结构，表达的意思是对 XXX 数据结构进行操作**
- **当需要存取的数据是字符串类型时（大多数情况下），使用 StringRedisTemplate**
- **当需要存取的数据是 Java Object 时，使用 RedisTemplate（需要定义好序列化策略）**
- **不需要使用 RedisConnection**

### 3.6、Kafka 在 SpringBoot 中的应用、

**Kafka 的概念是非常复杂的，包含很多名词（例如：broker、topic、partition、producer、consumer），且都需要大家去理解掌握。但是，spring-kafka 将对 Kafka 的使用封装的十分简单。发送消息即 send、消费消息即 KafkaListener。下面，我来总结下在 SpringBoot 中使用 Kafka 的三个步骤：**

- **Maven 依赖和程序配置**

  ```xml
  <!-- 需要注意 pom 版本要适应 Kafka 的版本 -->
  <dependency>
      <groupId>org.springframework.kafka</groupId>
      <artifactId>spring-kafka</artifactId>
      <version>2.2.0.RELEASE</version>
  </dependency>
  ```

  ```xml
  spring:
    kafka:
      # broker 列表，数组结构
      bootstrap-servers:
        - 127.0.0.1:9092
      consumer:
        # 消费者默认的 group id
        group-id: imooc-coupon-x
        # 消费者默认的消费策略，这里指的是从最新的位置开始消费，即不管之前的消息
        auto-offset-reset: latest
  ```

- **发送 Kafka 消息**

  **首先，需要注入 KafkaTemplate<String, String>，两个泛型分别是 key 和 value 的类型。key 用于做分区的 hash，value 则是 kafka 消息。之后，就可以通过 send 方法发送消息。send 有很多重载方法，最简单的一种（也是本系统中所使用的）如下所示：**

  ```java
  public ListenableFuture<SendResult<K, V>> send(String topic, @Nullable V data) {
  	ProducerRecord<K, V> producerRecord = new ProducerRecord<>(topic, data);
  	return doSend(producerRecord);
  }
  ```

  **对于这个 send 方法，可以发现：**

  - **key 并不需要传递，即为 null，代表使用默认的消息分区策略**
  - **是个异步方法，因为返回 Future 对象**
  - **消费 Kafka 消息**

  **消费 Kafka 消息，只需要在相应的处理方法上标注 @KafkaListener 注解即可，并在注解中指定相关的属性。注解源码解释如下：**

  ```
  public @interface KafkaListener {
  
    ......
  
    // 消费的 topic 数组
  	String[] topics() default {};
  
  	// 消费的 topic 正则表达式
  	String topicPattern() default "";
  
  	// 消费指定 topic 的 partition
  	TopicPartition[] topicPartitions() default {};
  
    ......
  
  	// 指定 group id，如果不指定，则使用 application 中配置的
  	String groupId() default "";
  
    ......
  }
  ```

   	

## 四、相关知识问题记录 