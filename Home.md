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