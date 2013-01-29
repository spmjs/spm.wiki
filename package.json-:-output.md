目前整个配置文件中最复杂的一个部分就是 **output** 配置，目前支持很多输出规则，而且也比较灵活，后续还会支持用户进行扩展。下面的内容会详细的说明具体的输出规则。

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

其中 package.json 内容如下：

```
{
    "name": "outputTest",
    "root": "test",
    "version": "0.0.1",
    "dependencies": {
      "widget": "arale/widget1.0.0/widget",
      "jquery": "gallery/jquery/1.7.2/jquery",
      "$": "gallery/jquery/1.7.2/jquery"
    },
    "output": {
      ...
    }
}

```

**依赖关系**：a 依赖 b 和 jQuery，b 依赖 c

## 默认合并

```
"output":{}
```

build 后输出：

```
dist/
	a.js
	a-debug.js
	b.js
	b-debug.js
	c.js
	c-debug.js
```

## 模块内合并依赖

```
"output":{"a.js": "."}
```

build 后输出：

```
dist/
	a.js
	a-debug.js
```

**注意**：
配置中 "output":{"a.js": "."} 的 a.js 必须是在 src 中存在的文件名。 SPM 会打包 a.js 和其所有的包内依赖。打包后的 a.js 包含 src 目录中 a.js, b.js 和 c.js 的内容。

## 全依赖合并

```
"output":{"a.js": "*"}
```

和 **模块内合并依赖类** 类似，不同的是输出的 a.js 除了包含 b.js 和 c.js 外，还会包含 jQuery 的内容。

**注意**：
这个和上面的内部合并依赖类似，配置中的 a.js 必须是在 src 中存在的文件名


## 数组依赖合并

```
 "array-merge.js": ["./a.js", "./b.js"]
```

将 a.js 和 b.js 打包成 array-merge.js。

## 复合规则的合并
上面我们看到的都是基本类型的合并方式，为了支持更加复杂的合并规则，我们也支持复合对象的合并规则。

### 指定排除规则的合并
通过这种方式我们可以排除某些模块
```
"a.js": {
    "includes": ".",
    "excludes": ["./b.js"]
}
```
```
"a.js": {
    "includes": "*",
    "excludes": ["#widget/1.0.0/widget"]
}
```

1. 和模块内合并规则基本一样，不过在合并的内容中排除了 **a.js** 这个内部模块。
2. includes 的规则和上面的基本规则一样。

```
"*": {
    "excludes": ['#jquery/1.7.2/jquery']
},
"a.js": {
    "includes": "*",
},
"b.js": "*"
```

我们也支持全局形式的模块排除，这样对于a.js, 还是 b.js 都会被排除 jquery 这个模块。

### 自定义模块文件的依赖合并
有些时候，我们输出的模块文件并不存在与我们的源文件中，这个时候就需要用到下面这种方式了。
```
"new_module.js": {
    "main": "./a.js",
    "includes": "*",
    "excludes": ["#widget/1.0.0/widget"]
}
```

build 后输出：

```
dist/
	new_module.js
	new_module-debug.js
```

通过配置 **main** 这种方式，我们可以输出一个并不在源文件中存在的模块。

**注意**
main 这个配置是我们进行依赖分析的基础模块。

### 更加负责的 includes 规则
有些时候，我们不光想合并某个模块的依赖，还想合并单独的几个文件，这个也是支持的.
```
"new_module2.js": {
    "main": "./allMerge.js",
    "includes": ["js/*js", "*"]
}
```

1. 通过 main 指定主模块
2. 首先我们会根据 **js/*.js** 可以统配多个文件。并合并起来
3. 然后在合并我们的 **allMerge.js** 这个模块的所有依赖的模块。

## 资源文件输出
我们也支持资源文件的输出
```
"sites": "sites/**/*.js"
```

## css文件输出
```
"a.css": ["./b.css", "./c.css"],
"b.css": "default"
```
目前css文件功能比较简单，仅支持简单的合并。

## 批量文件的模块输出 (新加功能，~1.0.0)
有些情况下我们要输出的模块比较多，可以通过在key上面使用通配符处理。
比如我们的源文件目录**src** 下面有4个模块,a.js, b.js, c.js, d.js. 原来需要这样配置:

```
"output": {
  "a.js": "default", // ==> ["./a.js"]
  "b.js": "default", // ==> ["./b.js"]
  "c.js": "default", // ==> ["./c.js"]
  "d.js": "default"  // ==> ["./d.js"]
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

---

下面是上面一个合并规则的汇总。需要注意的地方就是 **对于 includes, excludes 这些规则中的内部模块一定要以 ./ 开头。来表明他的位置。
```
{
    "name": "outputTest",
    "root": "test",
    "version": "0.0.1",
    "dependencies": {
      "widget": "arale/widget/1.0.2/widget",
      "jquery": "gallery/jquery/1.7.2/jquery",
      "$": "gallery/jquery/1.7.2/jquery"
    },
    "output": {
      "new_module.js": {
        "main": "./allMerge.js",
        "includes": ["./a.js", "./b.js", ".", "./c.js"]
      },
      "new_module2.js": {
        "main": "./allMerge.js",
        "includes": ["js/*js", "*"]
      },
      "localMerge.js": ".",
      "allMerge.js": "*",
      "arrayMerge.js": ["./arrayMerge.js", "./a.js", "./b.js", "./c.js"],
      "excludeMergeA.js": {
        "includes": ".",
        "excludes": ["./a.js"]
      },
      "excludeMergeB.js": {
        "includes": "*",
        "excludes": ["arale/widget/1.0.2/widget"]
      },
      "*": {
        "excludes": ["gallery/jquery/1.7.2/jquery", "./plugins/p2.js"]
      },
      "sites1": "sites/**/*.js",
      "plugins/*.js": "default"
    }
}

```