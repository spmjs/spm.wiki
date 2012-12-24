这里说的插件主要是针对外部扩展的. spm 目前的插件机制是很简单的，开发一个插件只需要下面几步:

## 创建一个 spm 项目
插件的部署和打包本身也是通过 spm 来完成的，和普通的 CMD 模块使用的规则上是一样的

## 插件需要简单遵循一定规范
```
var plugin = module.exports = Plugin.create('json');

plugin.run = function(project, callback) {
  callback();
}
```
其实上面这段话就构成了一个最基本的插件。在 spm 中整个插件的执行都是串行的，目前还不支持并行执行.现在只需要在 run 函数里面添加你所需要执行的代码就行了。其中 project 这个对象里面提供了整个的项目信息，所以通过这个对象基本上可以完成大部分的操作。
> TODO project 接口详解

## 内置了很多使用的模块 
为了方便插件的开发，spm 在调用插件的时候会给插件设置很多全局变量，插件可以直接使用。目前有

* Plugin 插件创建
* fsExt 文件操作辅助
* moduleHelp 模块操作辅助
* Ast ast 的一些辅助操作。
* DepUtil 模块的简单的依赖分析辅助

还有一些就是 spm 依赖的模块，插件也可以直接 require 使用
* underscore 
等等

## 代码示例
[spm-alipay-deploy](https://github.com/spmjs/plugin-alipay-deploy)

[spm-online-status](https://github.com/spmjs/plugin-online-status)

[spm-json](https://github.com/spmjs/plugin-json)