SPM 在操作过程中会涉及到下面几类配置文件

### 标准项目配置文件
```
{
    "name": "example",
    "parent": "../config.json",
    "version": "1.0.0",
    "dependencies": {
        "$": "$",
        "handlebars": "1.0.0",
        "base": "#base/0.9.16/base"
    },
    "output": {
        "name.js": ".",
        "name2.js": ['n1.js', 'n2.js']
    }
}
```

### 项目配置
对于一个项目下面的模块可以抽象出来一部分公用配置
```
{
    "root": "alipay",
    "sources": ["arale.alipay.im:8000"]
}
```

### 系统配置
对于当前用户所有的项目生效，放置在 `~/.spm/config.json`
{
    "root": "#",
    "sources": ["modules.seajs.org"]
}

### 源配置
我们还可以对使用同一源的模块设置相关配置，一般放置类似下面的位置
 `http://arale.alipay.im:8000/alipay/config.json`
```
{
 "root": "alipay",
 "servers": {
    "dev": {
       "user": "dev",
       "pass": "dev123"
    }
  },
  "deploy": {
    "#": "arale",
    "server": "dev",
    "host": "assets.dev.alipay.net",
    "path": "/home/dev/static/dev/static/"
   }
}
```