## maven项目的目录结构
```
--maven_project
  |--src
  |  |--main
  |  |  |--java
  |  |  |--resources
  |  |
  |  |--test
  |     |--java
  |     |--resources
  |
  |--target
  |  |--classes
  |  |--test-classes
  |
  |-pom.xml                # Project Object Model 项目对象模型

```

## 常用的maven命令
* `mvn clean`          # 清理target中的目录文件
* `mvn compile`        # 编译主程序 
* `mvn test-compile`   # 编译单元测试程序
* `mvn test`           # 执行单元测试
* `mvn package`        # 打包，生成目标文件到target
* `mvn install`        # 安装，把项目打包好，安装到`~/.2m/repository`，别的项目就可通过`POM.xml`引用。

## 生命周期
* clean > compile > test-compile > test > package > install > deploy
* 无论执行该生命周期的那个阶段，前面的阶段都会按顺序执行
* 三套常用的生命周期：
```
1) Clean LifeCycle   # 真正构建前，先清理
2) Default LifeCycle # 核心的构建部分：编译，测试，打包，安装，部署等
3) Site LifeCycle    # 生成项目报告，站点，发布站点
```

## ubuntu下通过mvn命令创建maven项目

###  生成web项目
```
mvn archetype:generate \
  -DgroupId=bing.com \
  -DartifactId=app \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```
参数说明
```
-DgroupId              #这个名会作为默认的package名，就是java文件中顶部的那名 package命令
-DartifactId           #这个名将被作为maven项目的文件夹根目录名
-DarchetypeArtifactId  #模板原型 见下文
-DinteractiveMode      #是否禁用交互的模式来创建工程，若已确认了前面的参数，可以不需要交互式创建
注：上面mvn执行后，将创建一个文件夹名叫“app”的maven项目，而默认的类包名为bing.com
当代码开发完成后，使用mvn package后，将生成一个jar,若bing.com下创建了一个叫Hello.java的类
则如，需要运行该jar的Hello类，则应该是这样:
java -cp ".jar" bing.com.Hello
```

archetype的常用模板原型
```
1，maven-archetype-quickstart
默认的Archetype,基本内容包括：
一个包含junit依赖声明的pom.xml
src/main/java主代码目录及一个名为App的类
src/test/java测试代码目录及一个名为AppTest的测试用例

2，maven-archetype-webapp
一个最简单的Maven war项目模板，当需要快速创建一个Web应用的时候可以使用它。生成的项目内容包括：
一个packaging为war且带有junit依赖声明的pom.xml
src/main/webapp/目录
src/main/webapp/index.jsp文件
src/main/webapp/WEB-INF/web.xml文件
```

### 生成的pom.xml文件
```
<?xml version="1.0" encoding="UTF-8"?>

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>bing.com</groupId>
  <artifactId>app</artifactId>
  <version>1.0-SNAPSHOT</version>

  <name>app</name>
  <!-- FIXME change it to the project's website -->
  <url>http://www.example.com</url>

  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>1.7</maven.compiler.source>
    <maven.compiler.target>1.7</maven.compiler.target>
  </properties>

  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.11</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <pluginManagement>
      <plugins>
        <plugin>
          <artifactId>maven-clean-plugin</artifactId>
          <version>3.1.0</version>
        </plugin>
        <plugin>
          <artifactId>maven-resources-plugin</artifactId>
          <version>3.0.2</version>
        </plugin>
        <plugin>
          <artifactId>maven-compiler-plugin</artifactId>
          <version>3.8.0</version>
        </plugin>
        <plugin>
          <artifactId>maven-surefire-plugin</artifactId>
          <version>2.22.1</version>
        </plugin>
        <plugin>
          <artifactId>maven-jar-plugin</artifactId>
          <version>3.0.2</version>
        </plugin>
        <plugin>
          <artifactId>maven-install-plugin</artifactId>
          <version>2.5.2</version>
        </plugin>
        <plugin>
          <artifactId>maven-deploy-plugin</artifactId>
          <version>2.8.2</version>
        </plugin>
        <plugin>
          <artifactId>maven-site-plugin</artifactId>
          <version>3.7.1</version>
        </plugin>
        <plugin>
          <artifactId>maven-project-info-reports-plugin</artifactId>
          <version>3.0.0</version>
        </plugin>
      </plugins>
    </pluginManagement>
  </build>
</project>
```



解释
```
<version> 常用的RC, alpha, beta, SNAPSHOT。在这里SNAPSHOT表示当前项目处在一个开发的阶段
<packaging> 该工程需要生成jar包
<properties> 定义了一可重用的变量 
<dependencies> 在这里各种定义依赖
<dependency> 具体的依赖包含groupid、artifactld、verison、scope、type（为jar时，可隐藏，war时必须显示声明）
<scope> 会影响传送依赖，表何时会用上该依赖，默认为compile
```

关于scope的可选值有
```
compile 
当 scope 未指定时的默认值，在编译，测试，运行时都需要，在所有的类路径都是可用的。

provided 
类似 compile，表示你希望在运行时由 JDK 或者容器去提供这些依赖。例如，当构建一个 web 项目的时候，我们会设置 Servlet API 相关的依赖的 scope 为 provided，因为这些类应该由容器提供。

runtime 
表示依赖在项目运行时需要被使用。

test 
表示依赖在测试的时候需要被使用。

system 
类似于 provided，但是本地依赖，有时候我们用到一些远程仓库中没有的依赖，就需要使用这个 scope，表示使用本地的依赖。

import （在 Maven 2.0.9 或更高版本中可用） 
此 scope 仅支持 pom 文件中 type 配置为 pom 的依赖，并只能在 <dependencyManagement> 中使用。相当于引入依赖管理。
```

** 关于`<dependencyManagement>` 与 `<pluginManagement>` **
子项目默认可以继承你的POM，但是，有时各别子项目不需要引用怎么处理呢？可以在父项目中使用上面说的managemet进行管理。

怎么管理呢？在父POM中使用`<dependencyManagement>` 把 `<dependencies>` 框起来，这时只是声明（groupid\artifactld\verison），并不会引入。需要引用的子项目，只需在POM中只需直接使用在正常的<dependency>中声明`groupid`及`artifactld` 即可版本号则使用父的ependencyManagement中声明的版本。

同理`pluginManagement`也一样。

注：通常版本<version>3.2.1<version> 表允许其它版本，但最好是该版本，如需要强制使用则应这们`[3.2.1]`


### 打包项目
```
cd app
mvn package
```
打包完成后，自动生成`target`目录
```
ls -l app/target/
-rw-rw-r-- 1 bing bing 2496 8月   3 17:40 app-1.0-SNAPSHOT.jar
drwxrwxr-x 3 bing bing 4096 8月   3 17:40 classes
drwxrwxr-x 3 bing bing 4096 8月   3 17:40 generated-sources
drwxrwxr-x 3 bing bing 4096 8月   3 17:40 generated-test-sources
drwxrwxr-x 2 bing bing 4096 8月   3 17:40 maven-archiver
drwxrwxr-x 3 bing bing 4096 8月   3 17:40 maven-status
drwxrwxr-x 2 bing bing 4096 8月   3 17:40 surefire-reports
drwxrwxr-x 3 bing bing 4096 8月   3 17:40 test-classes
```
`app-1.0-SNAPSHOT.jar` 为生成的目标jar

### 运行项目
```
cd app
java -cp target/app-1.0-SNAPSHOT.jar bing.com.App 
```

### 生成网站
```
mvn site
```
### 
## 常用的指令

