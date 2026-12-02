### 解压

```shell
sudo tar zxf openjdk-11.0.2_linux-x64_bin.tar.gz -C /srv
```

### 设置环境变量

```shell
sudo nano /etc/profile

# 追加内容
export JAVA_HOME="/srv/jdk-11.0.2"
export PATH="$JAVA_HOME/bin:$PATH"

# 设置生效
sudo source /etc/profile

# 检查状态
java -version
## 输出内容
openjdk version "11.0.2" 2019-01-15
OpenJDK Runtime Environment 18.9 (build 11.0.2+9)
OpenJDK 64-Bit Server VM 18.9 (build 11.0.2+9, mixed mode)

```

### macOS

```
nano ~/.profile

export JAVA8HOME=$(/usr/libexec/java_home -v 1.8)
export JAVA11HOME=$(/usr/libexec/java_home -v 11)
export JAVA17HOME=$(/usr/libexec/java_home -v 17)
export JAVA21HOME=$(/usr/libexec/java_home -v 21)
export PGHOME="/Applications/Postgres.app/Contents/Versions/latest"
export PATH="$PGHOME/bin:$JAVA8HOME/bin:$PATH"

source ~/.profile
```

### native2ascii

```cmd
C:\Users\chensheng>native2ascii
一
\u4e00

C:\Users\chensheng>native2ascii -reverse
龟
\u9f9f
```

