## mvn 手动添加依赖包

### `mvn install`有什么用？
该命令用于将现有的maven项目编译，并打包成一个jar\war等java包，然后自动安装到maven本地仓库(`~/.m2/resp~~`)

安装完成后，会把打包好的*.jar还有一个pom.xml文件放到 maven仓库中，然后，其它新创建的mvn项目就可以在POM.xml添加引用这些个项目，通过指定`groupId`,`artifactId`,`version` 这三个坐标，就可在别的项目中直接引用maven仓库中的项目。