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
