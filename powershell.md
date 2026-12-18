### Get-Date
```console
PS C:\Users\xxx> Get-Date -Format "yyyy-MM-ddTHH:mm:ssK"
```

```text
2026-12-02T13:49:45+08:00
```

```console
PS C:\Users\xxx> Get-Date -UFormat "%s"
```

```text
1796220105.72213
```

### 变更代码页为UTF-8

```
# Run As Administrator

# 创建或检查配置文件
if (!(Test-Path -Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }

# 编辑配置文件
notepad $PROFILE

# 添加编码设置代码
$OutputEncoding = [console]::InputEncoding = [console]::OutputEncoding = New-Object System.Text.UTF8Encoding
chcp 65001 | Out-Null

# 允许加载脚本（若重启后报错）
Set-ExecutionPolicy RemoteSigned
# 输入 Y 确认

# GBK
# chcp 936

# 修复变更
# Set-ExecutionPolicy Restricted
# 输入 Y 确认

# 查看当前代码页
# PS C:\Users\xxxx> chcp
# 活动代码页: 936
## Active code page: 936 

# 
# PS C:\Users\xxxx\Documents\Temp\spring-boot-mybatis-thymeleaf-demo> $PROFILE
# C:\Users\xxxx\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1
```

### 环境变量名称及值

```
PS C:\Users\xxxx> Get-ChildItem Env:

Name                           Value
----                           -----
ADSK_CLM_WPAD_PROXY_CHECK      FALSE
ALLUSERSPROFILE                C:\ProgramData
APPDATA                        C:\Users\xxxx\AppData\Roaming
CommonProgramFiles             C:\Program Files\Common Files
CommonProgramFiles(x86)        C:\Program Files (x86)\Common Files
CommonProgramW6432             C:\Program Files\Common Files


```

