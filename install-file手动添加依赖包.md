## mvn 手动添加依赖包

### `mvn install`有什么用？
该命令用于将现有的maven项目编译，并打包成一个jar\war等java包，然后自动安装到maven本地仓库(`~/.m2/resp~~`)

安装完成后，会把打包好的*.jar还有一个pom.xml文件放到 maven仓库中，然后，其它新创建的mvn项目就可以在POM.xml添加引用这些个项目，通过指定`groupId`,`artifactId`,`version` 这三个坐标，就可在别的项目中直接引用maven仓库中的项目。

### 中央仓库没有的包怎么安装到本地使用呢？

答案是通过`mvn install:install-file`命令

#### 手动安装依赖包到maven步骤

step.1 下载依赖jar `Hello-1.0.1.jar` 到 `~/Downloads/Hello-1.0.1.jar`

step.2 使用 `mvn install:install-file`命令
```
mvn install:install-file -DgroupId=ccom.fasterxml.jackson.core -DartifactId=jackson-core Dversion=2.6.5 -Dpackaging=jar -Dfile=~/Downloads/jackson-core-2.6.5.jar
```