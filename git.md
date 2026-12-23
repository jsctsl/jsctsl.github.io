### 查询标签

```
git tag -l "thymeleaf-3.1.5.RELEASE"
```

### 在指定标签下创建分支版本

```
git checkout -b thymeleaf-3.1.5.RELEASE thymeleaf-3.1.5.RELEASE

或
git switch -c thymeleaf-3.1.4.RELEASE thymeleaf-3.1.4.RELEASE
```

### 切换分支

```
git checkout thymeleaf-3.1.4.RELEASE

或
git switch thymeleaf-3.1.5.RELEASE
```

### 设置远程库地址并推送
```
git remote add origin git@github.com:xxxx/xxxx.git
git push -u origin master

```

### 修改远程库地址
```
git remote set-url origin git@github.com:xxxx/xxxx.git
```

### 检查当前远程库
```
git remote -v
```

### 远程设置

```
nas214se

mkdir jsc
cd jsc
git init --bare

```



### 本地设置

```
mkdir jsc
cd jsc
git init
echo "****" > readme.md
git add .
git commit -m "add file readme.md"

git remote add origin ssh://ChenSheng@192.168.200.248:/volume1/git/jsc

```



### 查看本地分支

```
git branch

```



### 设置本地用户名和邮箱

```
git config user.name "chensheng"
git config user.email "jan.sheng.chen@foxmail.com"

```



### 首次推送

```
git push -u origin master
```



### 后续推送

```
git push origin master

```



### 本地仓库状态

```
git status

```



### Github

```
本地新建密钥对 

github新建空库
github添加公钥

本地修改配置 .ssh/config
    Host github.com
        HostName github.com
        User git
        Port 22
        IdentityFile ~/.ssh/id_rsa_github

本地添加远程仓库
git remote add github git@github.com:xxxx/xxxx.git

本地首次推送
git push -u github master

本地后续推送
git push github master
```

