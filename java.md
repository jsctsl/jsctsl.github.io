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

### Windows

```
-- 环境变量
JAVA8_HOME=C:\Program Files\Java\jdk1.8.0_202
JAVA21_HOME=C:\Program Files\Java\jdk-21.0.2
JAVA_HOME=%JAVA8_HOME%
PATH=%PATH%;%JAVA_HOME%\bin

-- Powershell 临时切换
$env:JAVA_HOME = $env:JAVA8_HOME
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"

-- CMD
set JAVA_HOME=%JAVA21_HOME%
set PATH=%JAVA_HOME%\bin;%PATH%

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


### jar文件的编译版本

```
import com.google.common.base.Strings;

public class GuavaVersionCheck {
    public static void main(String[] args) {
        String javaVersion = System.getProperty("java.version");
        System.out.println("当前运行环境 Java 版本: " + javaVersion);
        String result = Strings.padStart("OK", 5, '-');
        System.out.println("Guava Strings 调用成功: " + result);
    }
}

// 自定义依赖库文件编译
// javac -encoding UTF-8 -cp guava-33.8.0-jre.jar GuavaVersionCheck.java

// 自定义依赖库文件运行文件
// java -Dfile.encoding=UTF-8 -cp .;guava-33.8.0-jre.jar GuavaVersionCheck

// macOS / Linux 下使用 grep 替换 findstr

// 查找jar文件内class文件
// jar -tf guava-33.8.0-jre.jar | findstr ".class"

// 字节码主版本号（Major Version）
// javap -verbose -cp guava-33.8.0-jre.jar com.google.common.xml.XmlEscapers | findstr "major version"
```

