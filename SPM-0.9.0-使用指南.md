简单、放心的包管理工具
===

安装
---

首先需要安装, node 和 npm: http://nodejs.org/#download

然后有两种安装方式:

###通过npm###

```
$ npm install spm -g
```

###通过源代码###

```
git clone https://github.com/seajs/spm.git
```
```
npm install spm/ -g
```

使用
---

目前我们的打包是基于配置文件，而且对模块的目录结构也有一定的要求，所以需要先了解下面的内容：

[package, sources and spm](https://github.com/seajs/spm/issues/148)
[配置文件详情](https://github.com/seajs/spm/wiki/package.json) 