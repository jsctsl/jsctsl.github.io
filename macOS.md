### 查看默认终端(Shell)

```bash
echo $SHELL

/bin/zsh
```

```
dscl . read ~/ UserShell

UserShell: /bin/zsh
```

```bash
echo $0

-zsh
```

```bash
nano ~/.zprofile

export MAVEN_PROJECT_VERSION=$(date "+%s")
```

```bash
env

MAVEN_PROJECT_VERSION=1796220703
```

