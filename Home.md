## Ubuntu 安装 Maven

### step.1 去官网下载 Maven

`https://maven.apache.org/download.cgi`

下载地址`Binary tar.gz archive`版

http://mirror.bit.edu.cn/apache/maven/maven-3/3.6.1/binaries/apache-maven-3.6.1-bin.tar.gz

### step.2 检查一下当前java环境

``
$ java -version
java version "1.8.0_201"
Java(TM) SE Runtime Environment (build 1.8.0_201-b09)
Java HotSpot(TM) 64-Bit Server VM (build 25.201-b09, mixed mode)
``

### step.3 解压maven压缩包到`/opt/maven`
```
sudo tar zxvf apache-maven-3.6.1-bin.tar.gz -C /opt/maven
```

### step.4 添加环境变量到 `/etc/profile.d`

创建`/etc/profile.d/maven.sh`文件，输入以下内容
```
export M2_HOME=/opt/maven/apache-maven-3.6.1
export CLASSPATH=$CLASSPATH:$M2_HOME/lib
export PATH=$PATH:$M2_HOME/bin
```
### step.5 使用环境变量生效
```
source /etc/profile
```

### step.6 查看maven安装情况
```
mvn -v
Apache Maven 3.6.1 (d66c9c0b3152b2e69ee9bac180bb8fcc8e6af555; 2019-04-05T03:00:29+08:00)
Maven home: /opt/maven/apache-maven-3.6.1
Java version: 1.8.0_201, vendor: Oracle Corporation, runtime: /usr/lib/jvm/java-8-oracle/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.15.0-55-generic", arch: "amd64", family: "unix"
```

### step.7 修改maven镜像源默认为aliyun
1. 在/home目录下生成maven/repository文件夹（可不修改）。注意：如果默认注释请释放注释
```
<localRepository>maven/repository</localRepository>
```

2. 修改源（一般用阿里云）
```
  <mirrors>
    <mirror>
      <id>nexus-aliyun</id>
      <mirrorOf>central</mirrorOf>
      <name>Nexus aliyun</name>
      <url>http://maven.aliyun.com/nexus/content/groups/public</url>
    </mirror>
  </mirrors>
```

## 坑
把export 写在 /etc/profile 或写在 /etc/profile.d/下 ，重启终端后，变量会失效

网上说写在`~/.bashrc` 或写在 `/etc/bash.bashrc`，虽然可以，但是，不知道为什么前终端前面的提示文会变成白色很不爽。

## 解
直接搞个软连接
```
sudo ln -s /opt/maven/apache-maven-3.6.1/bin/mvn /bin/mvn
```