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

