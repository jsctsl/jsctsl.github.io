[Groovy Site](https://groovy.apache.org/index.html)

### 版本

| Groovy 版本      | 运行所需的最低 Java 版本 | 备注                             |
| ---------------- | ------------------------ | -------------------------------- |
| **Groovy 3.0.x** | Java 8                   | 长期稳定版，经典项目常用         |
| **Groovy 4.0.x** | **Java 8**               | **支持 Java 8 的最后一个大版本** |
| **Groovy 5.0.x** | **Java 11**              | 从此版本起正式放弃 Java 8 支持   |
| **Groovy 6.0+**  | **Java 17**              | 进一步提高最低门槛至 JDK 17      |

[下载地址](https://groovy.apache.org/download.html)

### 配置

```
%USERPROFILE%\bin\groovy-4.0.33

GROOVY_HOME=%USERPROFILE%\bin\groovy-4.0.33
Path=%Path%;%GROOVY_HOME%\bin;

PS C:\Users\xxxx> groovy -v
Groovy Version: 4.0.33 JVM: 1.8.0_202 Vendor: Oracle Corporation OS: Windows 10
```

### 简单使用

```
%USERPROFILE%\Documents\groovy\hello.groovy

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.ZoneOffset;
import java.time.Instant;
import java.time.temporal.ChronoField;

Instant now = LocalDateTime.now().toInstant(ZoneOffset.UTC);
long epochSecond = now.getEpochSecond();
long epochMilli = now.toEpochMilli();
System.out.println(epochSecond); // 1796641819
System.out.println(epochMilli); // 1796641819810


PS C:\Users\xxxx\Documents\groovy> groovy .\hello.groovy
1796641819
1796641819810
```

### H2 密码及文件加密

```
// groovy -cp "C:\Users\xxxx\bin\h2\bin\h2-2.1.214.jar" hash.groovy
// groovy -cp "C:\Users\xxxx\bin\h2\bin\h2-2.2.224.jar" hash.groovy

// @Grab('com.h2database:h2:2.2.224') // 若项目已引入 h2 依赖（如 Spring Boot 2.7 默认的 2.1.214），可删除此行
import org.h2.security.SHA256
import org.h2.util.StringUtils

def generateH2PasswordHash(String username, String plainPassword) {
    // 1. H2 要求用户名必须转为大写（与 @password_hash 规则一致）
    String upperUser = username.toUpperCase(Locale.ROOT)
    
    // 2. 调用 H2 内部核心算法计算哈希字节数组
    byte[] hashBytes = SHA256.getKeyPasswordHash(upperUser, plainPassword.toCharArray())
    
    // 3. 转为十六进制字符串
    return StringUtils.convertBytesToHex(hashBytes)
}


// 调用示例
def hash = generateH2PasswordHash("sa", "xxxxx1")
println "H2 Password Hash: ${hash}"
hash = generateH2PasswordHash("file", "xxxxx2")
println "H2 File Hash: ${hash}"

// Console Output
// H2 Password Hash: 5680a73c258e12b8dfc097e451e2c490d73917c27d7a0627d36ea2d81c074b01
// H2 File Hash: 3fccae54a7a1cbce8dd6d90a4662d1a5811fd72c57b783ae901f7d19ed55b4fe
```