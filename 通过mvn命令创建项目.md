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
  |-pom.xml

```

## ubuntu下通过mvn命令创建maven项目

### 1) 生成Java SE项目
```
mvn archetype:generate -DgroupId=com.wber -DartifactId=javase
```

