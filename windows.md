### 启动菜单位置

```
win+r

-- All Users / System-wide
-- C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp
shell:common startup

-- Per-user
-- %USERPROFILE%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup
shell:startup
```

### 端口占用查询

```
netstat -ano | findstr 3306
```

### Windows Power Shell 版本

```
PS C:\Users\chensheng> $PSVersionTable

Name                           Value
----                           -----
PSVersion                      5.1.19041.7802
PSEdition                      Desktop
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0...}
BuildVersion                   10.0.19041.7802
CLRVersion                     4.0.30319.42000
WSManStackVersion              3.0
PSRemotingProtocolVersion      2.3
SerializationVersion           1.1.0.1


PS C:\Users\chensheng> $PSVersionTable.PSVersion

Major  Minor  Build  Revision
-----  -----  -----  --------
5      1      19041  7802
```

### 安装 Windows Terminal

```
https://github.com/microsoft/terminal

PS C:\Users\chensheng\Downloads> Add-AppxPackage .\Microsoft.WindowsTerminal_1.25.2733.0_8wekyb3d8bbwe.msixbundle
```

### 运行 Windows Terminal

```
Win + R
wt.exe

```

### 卸载 Windows Terminal

```
PS C:\Users\chensheng> Get-AppxPackage -Name "Microsoft.WindowsTerminal"

# To be verified / TBV
# 1. 从所有现有用户的账户中卸载
# Get-AppxPackage -AllUsers -Name "Microsoft.WindowsTerminal" | Remove-AppxPackage -AllUsers
# 2. 从系统的预装包缓存（Provisioned Package）中移除，防止系统更新时自动装回
# Get-AppxProvisionedPackage -Online | Where-Object {$_.PackageName -like 
```

### 修改CMD代码页为UTF-8

```
C:\Users\chensheng>chcp 65001

# 默认代码页GBK
# chcp 936 
# 查看当前正在使用的代码页
# chcp

# TBV 注册表修改不失效
# HKEY_CURRENT_USER\Console\%SystemRoot%_System32_cmd.exe 或 HKEY_CURRENT_USER\Console
# 
# 新建 DWORD (32位) 值
# CodePage
# 十进制 65001
```

### 网络名称

```
-- 注册表
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList\Profiles
[{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}...]
ProfileName

-- 本地安全策略
secpol.msc
网络列表管理器策略
```

