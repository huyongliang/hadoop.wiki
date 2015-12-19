# 0 prepare
## 0.1 modify hostname
```
vi /etc/sysconfig/network
```
## 0.2 iptables
```
service iptables stop
```
# 1 jdk config
## 1.1 查看linux版本
```getconf LONG_BIT```
## 1.1 配置java环境变量
```shell
export JAVA_HOME=/data/jdk7
export PATH=$JAVA_HOME/bin:$PATH
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
```
# 2 hadoop配置
## 2.0 prepare
### 2.0.0 hadoop文件
```tar -zxvf hadoop-tar.gz -C /hadoop/hadoop262```
### 2.0.1 hadoop 环境变量
```shell
export HADOOP_HOME=/hadoop/hadoop262
export PATH=$JAVA_HOME/bin:$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$PATH
```
## 2.1 hadoop 配置文件(/hadoop/hadoop262/etc/hadoop)
### 2.1.0 hadoop-env.sh
```shell
# 大概25行左右 修改JAVA_HOME
# 原来是export JAVA_HOME=${JAVA_HOME}必须改成具体值
export JAVA_HOME=/data/jdk7
export HADOOP_HOME=/hadoop/hadoop226
```
### 2.1.1 core-site.xml
```xml
<configuration>
	<!-- 用来指定HDFS的老大(NameNode)的地址 --> 
       <property>
                <name>fs.defaultFS</name>
                <value>hdfs://hadoop:9000</value>
        </property>
        <!-- 用来指定hadoop运行时产生的临时文件存放目录  -->
        <property>
                <name>hadoop.tmp.dir</name>
                <value>/hadoop/hadoop262/tmp</value>
        </property>
</configuration>
```
### 2.1.2 hdfs-site.xml
```xml
<configuration>
	<!-- 指定 HDFS 保存数据的副本数 -->
        <property>
                <name>dfs.replication</name>
                <value>1</value>
        </property>
</configuration>
```

### 2.1.3 mapred-site.xml
```xml
<configuration>
    <!-- 告诉 hadoop:以后MapReduce运行在yarn上  -->
    <property>
            <name>mapreduce.framework.name</name>
            <value>yarn</value>
    </property>
</configuration>
```
### 2.1.4 yarn-site.xml
```xml
<configuration>
    <!-- 指定yarn的老大(resourceManager)的地址 -->
    <property>
            <name>yarn.resourcemanager.hostname</name>
            <value>hadoop</value>
    </property>

    <!-- 告诉NodeManager: 获取数据的方式是shuffle的方式 -->
    <property>
            <name>yarn.nodemanager.aux-services</name>
            <value>mapreduce_shuffle</value>
    </property>
</configuration>
```
## 2.2 格式化HDFS
```hdfs namenode -format```

## 2.3 启动

``` start-all.sh ```
> 可用```http://${hostname}:50070```或者```http://${hostname}:8088```访问



# 3 其他配置

## 3.0 ssh免登陆

```shell
# 1 生成密钥
ssh-keygen -t rsa
# 2 复制公钥
cp ~/.ssh/id_rsa.pub ~/.ssh/authorized_keys
# 2 如果文件authorized_keys已经存在 可用如下命令追加
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
# 2 或者可用命令直接发送公钥
ssh-copy-id ${dest_host}
```

# 3.1 sshd 开机自启动
```shell
# 查看状态
chkconfig --list sshd
#sshd	0:off	1:off	2:off	3:off	4:off	5:off	6:off
#设置开机自动
chkconfig sshd on
#状态变成:
#sshd 	0:off	1:off	2:on	3:on	4:on	5:on	6:off
```

# 4 FAQ

- 未免出现其他问题，可将防火墙关闭