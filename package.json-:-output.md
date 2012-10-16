目前整个配置文件中最复杂的一个部分就是**output**配置，目前支持很多输出规则，而且也比较灵活，后续还会支持用户进行扩展。下面的内容会详细的说明具体的输出规则。

假定一个模块叫 outputTest,文件结构如下：

```
outputTest/
    dist/
    src/
        a.js
        b.js
        c.js
    package.json
    ...
```

模块的 package 配置如下：

```
{
    "name": "outputTest",
    "root": "",
    "version": "0.0.1",
    "dependencies": {
      "widget": "1.0.0",
      "jquery": "1.7.2",
      "$": "jquery/1.7.2/jquery"
    },
    "output": {
      ...
    }
}

```

```
{
    "name": "outputTest",
    "root": "",
    "version": "0.0.1",
    "dependencies": {
      "widget": "1.0.0",
      "jquery": "1.7.2",
      "$": "jquery/1.7.2/jquery"
    },
    "output": {
      "local-merge.js": ".",
      "all-merge.js": "*",
      "newarray-merge.js": ["array-merge.js", "a.js", "b.js", "c.js"],
      "exclude-merge-a.js": {
        "includes": ".",
        "excludes": ["a.js"]
      },
      "exclude-merge-b.js": {
        "includes": "*",
        "excludes": ["#widget/1.0.0/widget"]
      },
      "*": {
        "excludes": ["#jquery/1.7.2/jquery", "plugins/p2.js"]
      },
      "sites": "sites/**/*.js",
      "*.js": "default",
      "**/*.js": "default"
    }
}

```
下面就详细说明下具体的输出规则:
### 基本合并
基于简单规则的合并

#### 数组依赖合并
```
 "newarray-merge.js": ["array-merge.js", "a.js", "b.js", "c.js"]
```
含义: 在dist目录输出newarray-merge.js, 文件内容是后面列出的内容

#### 模块内合并依赖
```
"local-merge.js": "."
```

含义: 在dist目录输出local-merge.js，其中local-merge.js必须存在与src中，文件的内容就是自己本身还和它在模块内的依赖.

####  全依赖合并
```
"all-merge.js": "*"
```
含义: 和**.**类似，不过不光合并模块内的文件，还会合并依赖的全局模块.

### 复合合并规则
这个和上面的简单规则类似，主要是增加了排除选项.

#### 模块内合并
```
"exclude-merge-a.js": {
    "includes": ".",
    "excludes": ["a.js"]
}
```
含义: 和模块内合并规则基本一样，不过在合并的内容中排除了**a.js**这个内部模块。

#### 全依赖合并
```
"exclude-merge-b.js": {
    "includes": "*",
    "excludes": ["#widget/1.0.0/widget"]
}
```
含义: 和全依赖一样，不过排除了widget这个模块.

### 资源文件输出
我们也支持资源文件的输出
```
"sites": "sites/**/*.js"
```

### 批量文件的模块输出 (新加功能，~0.9.12-dev)
有些情况下我们要输出的模块比较多，可以通过在key上面使用通配符处理。
比如我们的源文件目录**src** 下面有4个模块,a.js, b.js, c.js, d.js. 原来需要这样配置:
```
"output": {
  "a.js": "default", // ==> ["a.js"]
  "b.js": "default", // ==> ["b.js"]
  "c.js": "default", // ==> ["c.js"]
  "d.js": "default"  // ==> ["d.js"]
}
```
这样的话比较繁琐，所以我们可以通过下面一种简化的方式:
```
"output": {
  "*.js": "default"
}
对于输出模块的匹配，我们支持glob的语法，具体的语法详情可以看下面的提示. 不过对于匹配模块的合并规则，目前主要就是这种默认的方式，使用`.,*`等合并模块规则的时候需要注意他们之间的依赖关系，如果输出的模块存在相互依赖的话，可能合并的时候会有问题.
```
这样的配置则会自动转换成上面的形式的.

关于资源文件输出，和模块排除，批量模块输出,我们支持glob的语法形式，所以相关语法可以参看.

https://github.com/isaacs/node-glob