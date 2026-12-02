### 分类
| :--- | :--- | :--- |
| 基础正则表达式    |  BRE | grep,sed,vi/vim |
| 扩展正则表达式    |  ERE | grep -E, sed -r , awk |
| Perl兼容正则表达式|  PCRE | Perl、Java、Python、JS、Go、PHP、C#、grep -P |

[在线测试](https://regex101.com/)

### 行尾空格
```regex
\h+$
```

### 空行
```regex
^\h*\R
```

### 量词
```regex
? {0,1}
* {0,}
+ {1,}
```