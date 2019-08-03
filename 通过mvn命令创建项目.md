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
  |-pom.xml                # Project Object Model 项目对象模式

```

## 常用的maven命令
* `mvn clean`          # 清理
* `mvn compile`        # 编译主程序 
* `mvn test-compile`   # 编译单元测试程序
* `mvn test`           # 执行单元测试
* `mvn package`        # 打包
* `mvn install`        # 安装


## ubuntu下通过mvn命令创建maven项目

### 1) 生成Java SE项目
```
mvn archetype:generate -DgroupId=com.wber -DartifactId=javase
```
参数说明
```
-DgroupId     #这个名会作为package名，就是java文件中顶部的那名 package命令
-DartifactId  #这个名将被作为maven项目的文件夹根目录名

注：上面mvn执行后，将创建一个文件夹名叫“javase”的maven项目，而默认的类包名为com.wber
当代码开发完成后，使用mvn package后，将生成一个jar,若com.wber下创建了一个叫Hello.java的类
则如，需要运行该jar的Hello类，则应该是这样:
java -cp ".jar" com.wber.Hello
```


### 2) 生成web项目
```
mvn archetype:generate \
  -DgroupId=com.mycompany.app \
  -DartifactId=my-app \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```
参数说明
```
-DgroupId
-DartifactId
```

### 打包项目
```
cd my-app
mvn package
```

### 运行项目
```
cd my-app
java -cp target/my-app-1.0-SNAPSHOT.jar com.mycompany.app.App 
```

### 生成网站
```
mvn site
```
### 
## 常用的指令

