**SPM** 可以简单的认为就是一个项目打包工具 `spm build`，他的执行过程就是把我们在开发中的模块给规范化([CMD](https://github.com/seajs/seajs/issues/242)) ，其中还会进行依赖分析，并根据一些参数配置进行些优化操作，比如合并压缩等。这样以便更好的把代码部署到生产环境中.
下面我们还是来通过一个例子来说明如何把**SPM**应用到你的项目当中.
开始之前首先要安装SPM了，如何安装参看 [安装指南](https://github.com/seajs/spm/wiki/Spm-%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97)
> 目前 SPM 有推荐的[目录结构](https://github.com/seajs/spm/wiki/%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84)和[配置](https://github.com/seajs/spm/wiki/package.json)，但是用户也可以使用任意的目录结构，不过在打包的时候需要通过参数来提供打包需要的信息. 下面的演示我们主要是针对默认的目录结构的.

现在有两个模块，一个组件模块Xbox, 一个业务模块App, 下面是相关目录结构。

首先一个标准的模块有3部分组成：

1. package.json 模块描述信息
2. src 源文件.
3. dist 打包后的文件， 里面包含了压缩的和未压缩(-debug)的两份文件. 需要注意的是需要把dist的代码部署到和id相关的目录，才能被正常访问，后面有具体演示. 

```
# 模块xbox目录结构
xbox
  src/
    xbox.js
  dist/
    xbox.js
    xbox-debug.js
  package.json
```

相关代码如下:
```
# package.json
{
  "name": "xbox",
  "root": "",
  "version": "0.0.1",
  "dependencies": {
    "base": "1.0.0"
  },
  "output": {
    "xbox.js": "."
  }
}

# xbox.js
define(function(require, exports) {
  exports.show = function() {
    alert('hi, Im a xbox!');
  };
});

# dist/xbox-debug.js
define("xbox/0.0.1/xbox-debug", [], function(require, exports) {
  exports.show = function() {
    alert('hi, Im a xbox!');
  };
});

# dist/xbox.js
define("xbox/0.0.1/xbox",[],function(e,t){t.show=function(){alert("hi, Im a xbox!")}});

```

app 模块相关代码和目录结构.
```
app/
  src/
    app.js
  dist/
    app-debug.js
    app.js
  pakcage.json

# package.json
{
  "name": "app",
  "root": "",
  "version": "0.0.1",
  "dependencies": {
    "xbox": "0.0.1"
  },
  "output": {
    "app.js": "."
  }
}

# src/app.js
define(function(require, exports) {
  var xbox = require('xbox');
  exports.show = function() {
    xbox.show();
  };
});

# dist/app-debug.js
define("app/0.0.1/app-debug", ["xbox/0.0.1/xbox-debug"], function(require, exports) {
  var xbox = require('xbox/0.0.1/xbox-debug');
  exports.show = function() {
    xbox.show();
  };
});

#dist/app.js
define("app/0.0.1/app",["xbox/0.0.1/xbox"],function(e,t){var n=e("xbox/0.0.1/xbox");t.show=function(){n.show()}});
```

整体的目录结构，用于演示，用户可以根据自己的情况去调整.
```
sources
  app/  # 参看上面目录
  xbox/ # 参看上面目录
public/
  index.html
  seajs/
    1.2.1/
      sea.js
      sea-debug.js
  jquery/
    1.7.2/
      jquery.js
  app/
    0.0.1/
      app.js
      app-debug.js
  xbox
    0.0.1/
      xbox.js
      xbox-debug.js
```
下面是相关目录和文件说明:
### index.html 
模拟首页，其中里面调用了app组件
```
<html>
  <head>
      <meta http-equiv="content-type" content="text/html; charset=utf-8">
      <title>spm examples</title>
       <script type="text/javascript" charset="utf-8"  src="./seajs/1.2.1/sea.js"></script>
       <script type="text/javascript" charset="utf-8">
           seajs.config({
               alias: {
                   "$": "jquery/1.7.2/jquery"
               } 
           });
       </script>
       <script type="text/javascript" charset="utf-8">
           seajs.use(['$', 'app/0.0.1/app'], function($, app) {
                $('#test').on('click', function() {
                    app.show();     
                });
           });
       </script>
  </head>
  <body>
      <input id="test" type="button" value="click me"/>
  </body>
</html>
```
其中需要说明的就是app代码的加载路径，可以参看https://github.com/seajs/seajs/issues/258 中中间关于base路径的说明。
不过最好还是仔细把[seajs docs](http://seajs.org/docs/#api)看下。

### seajs, jquery
这两部分可以通过在public目录执行下面命令:
```
spm install seajs
spm install jquery
```
spm 会从默认源中去下载最新的seajs和jquery代码到本地目录。

### app, xbox
默认我们执行`spm build`打包后，代码只会存在dist目录，而且这个代码需要被复制到对应的目录才能被页面访问和执行。
目前我们的`spm deploy`命令可以帮助把我们的模块部署到对应的目录，其中支持本地和远程部署,其中远程部署会有单独的文档来说明，在这里先看本地部署。我们在app和xbox目录可以分别执行:
```
spm deploy --local=../../public
```
执行这个命令后就会把打包后的文件部署到你指定的public目录中正确的模块可访问位置.

好了，整个就介绍完了？说了这么多，怎么可以快速验证呢？
我们可以到 public这个目录执行下面命令:
```
spm server
```
这个命令可以快速启动一个web服务，默认端口号是8000, 用户可以通过 `-p 8002` 来指定其他端口。
好了执行后就可以 访问 `http://127.0.0.1:8000/index.html` 来访问这个页面了.

这样一个基本的例子就介绍完了，其中文档涉及到的相关命令可以参看[其他文档](https://github.com/seajs/spm/wiki).


 