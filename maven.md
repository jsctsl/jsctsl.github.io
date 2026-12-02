### 内置生命周期及其最常用的阶段依次为
```text
clean - clean
default - validate, compile, test, package, verify, install, deploy
site - site, site-deploy
```

### Command
```console
\$ mvn -v
## Apache Maven 3.9.12 (848fbb4bf2d427b72bdb2471c22fced7ebd9a7a1)
## Maven home: C:\Users\xxxx\bin\apache-maven-3.9.12
## Java version: 1.8.0_202, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk1.8.0_202\jre
## Default locale: zh_CN, platform encoding: GBK
## OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"

\$ mvn dependency:tree

\$ mvn -h
## usage: mvn [options] [<goal(s)>] [<phase(s)>]

## Options:
##  -am,--also-make                         If project list is specified,
##                                          also build projects required by
##                                          the list
##  -amd,--also-make-dependents             If project list is specified,
##                                          also build projects that depend
##                                          on projects on the list
##  -B,--batch-mode                         Run in non-interactive (batch)
##                                          mode (disables output color)
##  -b,--builder <arg>                      The id of the build strategy to
##                                          use
##  -C,--strict-checksums                   Fail the build if checksums don't
##                                          match
##  -c,--lax-checksums                      Warn if checksums don't match
##     --color <arg>                        Defines the color mode of the
##                                          output. Supported are 'auto',
##                                          'always', 'never'.
##  -cpu,--check-plugin-updates             Ineffective, only kept for
##                                          backward compatibility
##  -D,--define <arg>                       Define a user property
##  -e,--errors                             Produce execution error messages
##  -emp,--encrypt-master-password <arg>    Encrypt master security password
##  -ep,--encrypt-password <arg>            Encrypt server password
##  -f,--file <arg>                         Force the use of an alternate POM
##                                          file (or directory with pom.xml)
##  -fae,--fail-at-end                      Only fail the build afterwards;
##                                          allow all non-impacted builds to
##                                          continue
##  -ff,--fail-fast                         Stop at first failure in
##                                          reactorized builds
##  -fn,--fail-never                        NEVER fail the build, regardless
##                                          of project result
##  -gs,--global-settings <arg>             Alternate path for the global
##                                          settings file
##  -gt,--global-toolchains <arg>           Alternate path for the global
##                                          toolchains file
##  -h,--help                               Display help information
##  -itr,--ignore-transitive-repositories   If set, Maven will ignore remote
##                                          repositories introduced by
##                                          transitive dependencies.
##  -l,--log-file <arg>                     Log file where all build output
##                                          will go (disables output color)
##  -llr,--legacy-local-repository          UNSUPPORTED: Use of this option
##                                          will make Maven invocation fail.
##  -N,--non-recursive                      Do not recurse into sub-projects
##  -npr,--no-plugin-registry               Ineffective, only kept for
##                                          backward compatibility
##  -npu,--no-plugin-updates                Ineffective, only kept for
##                                          backward compatibility
##  -nsu,--no-snapshot-updates              Suppress SNAPSHOT updates
##  -ntp,--no-transfer-progress             Do not display transfer progress
##                                          when downloading or uploading
##  -o,--offline                            Work offline
##  -P,--activate-profiles <arg>            Comma-delimited list of profiles
##                                          to activate
##  -pl,--projects <arg>                    Comma-delimited list of specified
##                                          reactor projects to build instead
##                                          of all projects. A project can be
##                                          specified by [groupId]:artifactId
##                                          or by its relative path
##  -q,--quiet                              Quiet output - only show errors
##     --raw-streams                        Ignored (Maven4 option)
##  -rf,--resume-from <arg>                 Resume reactor from specified
##                                          project
##  -s,--settings <arg>                     Alternate path for the user
##                                          settings file
##  -t,--toolchains <arg>                   Alternate path for the user
##                                          toolchains file
##  -T,--threads <arg>                      Thread count, for instance 4
##                                          (int) or 2C/2.5C (int/float)
##                                          where C is core multiplied
##  -U,--update-snapshots                   Forces a check for missing
##                                          releases and updated snapshots on
##                                          remote repositories
##  -up,--update-plugins                    Ineffective, only kept for
##                                          backward compatibility
##  -v,--version                            Display version information
##  -V,--show-version                       Display version information
##                                          WITHOUT stopping build
##  -X,--debug                              Produce execution debug output

\$ mvn verify

# mvn help:effective-pom | grep -A 5 "maven-dependency-plugin"

# 有效 POM
\$ mvn help:effective-pom -Doutput=effective-pom.xml


```


### POM Template
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>me.tsl</groupId>
  <artifactId>lib</artifactId>
  <version>0.0.1</version>

  <!-- Apache Maven 3.9.12 -->

  <properties>
    <maven.build.timestamp.format>yyyyMMddHHmm</maven.build.timestamp.format>
    <!-- 统一指定源码和资源文件的编码格式为 UTF-8 -->
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
    <!-- 跳过测试运行 -->
    <!-- <skipTests>true</skipTests> -->
    <!-- 如果想连测试代码都不编译，改用下面这行： -->
    <!-- <maven.test.skip>true</maven.test.skip> -->
  </properties>


  <dependencies>
    <dependency>
      <groupId>com.google.guava</groupId>
      <artifactId>guava</artifactId>
      <version>33.8.0-jre</version>
    </dependency>
    <!-- <dependency> -->
      <!-- <groupId>com.jetbrains.intellij.java</groupId> -->
      <!-- <artifactId>java-gui-forms-rt</artifactId> -->
      <!-- 版本号对应 IDEA 内部构建号 -->
      <!-- <version>263.7307.368</version> -->
    <!-- </dependency> -->
    <!-- <dependency> -->
      <!-- <groupId>com.jetbrains.intellij.java</groupId> -->
      <!-- <artifactId>java-gui-forms-compiler</artifactId> -->
      <!-- 版本号对应 IDEA 内部构建号 -->
      <!-- <version>263.7307.368</version> -->
    <!-- </dependency> -->


    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter-api</artifactId>
      <version>5.14.5</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <repositories>
    <!-- <repository> -->
        <!-- <id>intellij-releases</id> -->
        <!-- <url>https://www.jetbrains.com/intellij-repository/releases</url> -->
    <!-- </repository> -->
    <!-- <repository> -->
      <!-- <id>intellij-dependencies</id> -->
      <!-- <name>IntelliJ Dependencies</name> -->
      <!-- <url>https://jetbrains.team</url> -->
    <!-- </repository> -->
  </repositories>

  <build>
    <finalName>${project.artifactId}-${project.version}-${custom.build.timestamp}</finalName>
    <plugins>

      <!-- 1. 复制依赖到 target/lib -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-dependency-plugin</artifactId>
        <version>3.7.0</version>
        <executions>
          <execution>
            <id>copy-dependencies</id>
            <!-- 绑定到 package 阶段，执行 mvn package 时自动触发 -->
            <phase>package</phase>
            <goals>
              <goal>copy-dependencies</goal>
            </goals>
            <configuration>
              <!-- 输出目录：target/lib -->
              <outputDirectory>${project.build.directory}/lib</outputDirectory>
              <!-- 只复制运行和编译期需要的依赖，排除 test 范围的依赖（如 junit） -->
              <includeScope>runtime</includeScope>
              <!-- 如果想去掉依赖包名上的版本号，可设为 true（默认 false） -->
              <stripVersion>false</stripVersion>
            </configuration>
          </execution>
        </executions>
      </plugin>


      <!-- 2. 在主 Jar 包的 MANIFEST.MF 中声明 Class-Path 指向 lib/ -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-jar-plugin</artifactId>
        <version>3.4.2</version>
        <configuration>
          <archive>
            <manifest>
              <!-- 自动将依赖添加到 Class-Path -->
              <addClasspath>true</addClasspath>
              <!-- 指定依赖前缀目录，必须与上面的 outputDirectory 对应 -->
              <classpathPrefix>lib/</classpathPrefix>
              <!-- 你的程序入口主类（按需填写） -->
              <mainClass>me.tsl.Main</mainClass>
            </manifest>
          </archive>
        </configuration>
      </plugin>

      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>build-helper-maven-plugin</artifactId>
        <version>3.6.0</version>
        <executions>
          <execution>
            <id>timestamp-property</id>
            <goals>
              <goal>timestamp-property</goal>
            </goals>
            <configuration>
              <!-- 自定义新属性名 -->
              <name>custom.build.timestamp</name>
              <pattern>${maven.build.timestamp.format}</pattern>
              <timeZone>Asia/Shanghai</timeZone>
              <locale>zh_CN</locale>
            </configuration>
          </execution>
        </executions>
      </plugin>
      <!-- <plugin> -->
        <!-- <groupId>org.apache.maven.plugins</groupId> -->
        <!-- <artifactId>maven-compiler-plugin</artifactId> -->
        <!-- <version>3.13.0</version> -->
        <!-- <configuration> -->
          <!-- <skip>true</skip> -->
        <!-- </configuration> -->
      <!-- </plugin> -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.2.5</version>
        <configuration>
          <!-- <skip>true</skip> -->
          <!-- 测试用例失败时仅记录报告，不中断 Maven 构建 -->
          <testFailureIgnore>true</testFailureIgnore>
        </configuration>
      </plugin>
    </plugins>
  </build>

</project>


```

### 下载依赖、源码及文档

```
# 依赖
mvn dependency:resolve -DincludeArtifactIds=slf4j-simple
# 依赖及文档
mvn dependency:resolve -Dclassifier=javadoc -DincludeArtifactIds=slf4j-simple
# 依赖及源码
mvn dependency:resolve -Dclassifier=sources -DincludeArtifactIds=slf4j-simple
```

