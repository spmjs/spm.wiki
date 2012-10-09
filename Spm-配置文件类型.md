SPM 在操作过程中会涉及到下面几类配置文件, 然后会根据用户执行命令的不同加载一个或多个配置文件，并按照顺序把内容合并起来，其中先入为主。
具体的合并规则如下:

1. 基本类型，后来的不会覆盖先加载的。
2. 数组，后来的会依次添加到后面。
3. 对象. 会进行内容合并，内容的规则参看 1.

其中还需要注意的是，以json为后缀的配置文件，一定要严格遵守JSON的语法，否则不能继续后续的打包操作.

下面就是我们常见的几类配置文件. 下面列出的属性都是和SPM 的一些操作相关的，具体的可以参看package.json里面的内容，下面是具体的配置样板.

### 标准项目配置文件 - [[package.json]]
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
        "*": {
            "excludes": ["#jquery/1.7.2/jquery", "n1.js"]
         },
        "name1.js": ".",
        "name2.js": ["n1.js", "n2.js"],
        "name3.js": {
             "includes": "*",
             "excludes": ["n1.js", "n2.js"]
        },
        "sites": "sites/*.js"
    }
}
```

### parent项目配置 
> 属性规则和上面的package.json一致.

对于一个项目下面的模块可以抽象出来一部分公用配置. 比如我们可以配置root, sources这类公用信息.
```
{
    "root": "alipay",
    "sources": ["arale.alipay.im:8000"]
}
```

### 系统配置
> 属性规则和上面的package.json一致.

对于当前用户所有的项目生效，放置在 `~/.spm/config.json` .目前主要用来存放默认源。
在spm 打包过程中，如果没有发现此文件，会自动初始化一个默认的.
```
{
    "root": "#",
    "sources": ["modules.seajs.org"]
}
```
### 源配置
我们还可以对使用同一源的模块设置相关配置，其实这个也可以看作是parent的一种扩展，区别就是一个在本地，一个在源上，这个源配置的主要用处在于配置一些涉及很多模块的，属性比较稳定的内容，而且配置改动后相关模块都会被应用到.
一般放置类似下面的位置.
 `http://arale.alipay.im:8000/alipay/config.json`
> 属性规则和上面的package.json一致.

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

在我们打包过程中的加载顺序如下:

1. 首先加载项目配置文件.
2. 如果有parent配置，尝试加载parent配置.
3. 如果用户配置 global-config 那么加载此配置.
4. 加载用户目录下面的config.json
5. 最后会尝试加载源配置.

所以如果大家可以根据自己的情况，把相关内容放置到对应的配置文件中.