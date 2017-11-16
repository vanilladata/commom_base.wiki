## 1. 简述
  在一个产品的生命周期中，开发人员需要先后在不同的环境中进行开发、测试等，而不同开发环境我们的数据源、代理类等的实现可能不同，如果我们能够将这些共有的配置信息抽取到配置文件，并且针对不同的环境进行分包/文件夹进行管理，那么我们的工程代买将变得非常简洁，本文介绍如果利用Spring中进行多环境配置的智能切换。

## 2.创建多个配置目录
* 以ES配置为例，配置两个环境，本地开发环境：dev 生产环境：prod
* 目录结构如下：
```
-+resources
 +--dsconf
      +--dev                         #本地开发环境
          +--esdatasource.properties #本地开发环境的ES配置文件
      +--prod                        #生产环境
          +--esdatasource.properties #生产环境的ES配置文件
```
* 文件内容如下：本例中只设置一个属性即数据源名称
```
#本地开发环境的ES配置文件:
dataSouceName = dev

#生产环境的ES配置文件:
dataSouceName = prod
```

## 3.指定项目/工程运行的环境
```
#在application.properties文件末尾指定
spring.profiles.active=prod

#tomcat容器中启动项目时候可以通过下面方式来指定
  #windows环境下：
    修改catalina.bat文件 在文件开始位置加入下面的命令:
      set JAVA_OPTS="-Dspring.profiles.active=prod"

  #linux环境下:
    修改catalina.sh文件，在文件开始位置加入下面的命令:
      JAVA_OPTS='-Dspring.profiles.active=prod'

```

## 4.在spring-content.xml文件中配置多个环境下各自对应的配置文件路径

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:util="http://www.springframework.org/schema/util"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:task="http://www.springframework.org/schema/task"
       xmlns:mvc="http://www.springframework.org/schema/mvc"

       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/util
       http://www.springframework.org/schema/util/spring-util.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context.xsd
       http://www.springframework.org/schema/mvc
       http://www.springframework.org/schema/mvc/spring-mvc.xsd
       http://www.springframework.org/schema/task
       http://www.springframework.org/schema/task/spring-task.xsd">
       
    <!-- 定义开发的profile -->
    <beans profile="dev">
        <!-- 只扫描开发环境下使用的类 -->
        <!-- 使用annotation 自动注册bean,并检查@Required,@Autowired的属性已被注入 -->
        <context:component-scan base-package="com.inter3i.extract"/>
        
        <!-- 加载开发使用的配置文件 -->
        <util:properties id="esDatasource" location="classpath:dsconf/dev/esdatasource.properties"/>
    </beans>

    <!-- 定义生产使用的profile -->
    <beans profile="prod">
        <!-- 只扫描生产环境下使用的类 -->
        <!-- 使用annotation 自动注册bean,并检查@Required,@Autowired的属性已被注入 -->
        <context:component-scan base-package="com.inter3i.extract"/>
        
        <!-- 加载生产使用的配置文件 -->
        <util:properties id="esDatasource" location="classpath:dsconf/prod/esdatasource.properties"/>
    </beans>
</beans>
```

## 5.编写要自动注入的实体类。
```
/**
 * 根据开发环境进行不同配置的自动切换
 */
@Component
public class ESDatasourceBean {

    @Value("#{esDatasource.dataSouceName}")
    private String dataSouceName;

}
```

## 6.编写JUnit测试类

```
通过@ActiveProfiles(value = "dev")注解指定运行JUnit测试类时候所指定的环境为dev

#注释:
-->在测试时候通过在测试类上面增加@ActiveProfiles注解来指定环境
-->在工程以web项目启动时候通过在spring.profiles.active=prod在application.properties文件中指定环境
```

* 测试类代码：
```
@ContextConfiguration(locations = {"/spring-content.xml"})
@ActiveProfiles(value = "dev")
@RunWith(SpringJUnit4ClassRunner.class)
public class AppTest {
    @Autowired
    private ESDatasourceBean esDatasourceBean;

    @Test
    public void testES() throws Exception {
        Assert.assertEquals("dev", esDatasourceBean.getDataSouceName());
    }
}
```