目前SPM的核心功能已经支持nodejs的接口调用，下面是相关使用指南.

## spm build
模块打包，这个其实和命令行调用`spm build`比较类似，不过是通过显示的参数传递.具体用法和主要参数如下:

```
var build = require('spm').getAction('build');
var options = {
  base: '/projects/widget'
};

build.run(options, function() {
  console.info('success');
});
```
具体 options 支持下面参数：
### 标准项目
下面的参数主要用于标准的模块项目打包
#### base (必选)
设置模块打包目录，对于标准模块，一般情况下只需要设置这一个参数就够了。 

#### baseModInfo
这个是设置模块基本信息，也就是说和 package.json 中对应的信息都可以通过这个配置进来。比如:
```
var options = {
   baseModInfo: {
       dependencies: {
           "$": "$",
           "overlay": "arale/overlay/0.9.12/overlay"
       },
       name: 'home',
       output: {"a.js": "."},
       root: 'local',
       version: '1.0.0'
   }
};

```
### 非标准项目
下面可以支持自由的目录结构，只要设置对应的参数，即可打包。

#### src
设置模块源文件目录，主要用于非标准目录结构. 用户可以通过这个参数指定需要打包模块的目录 `/projects/app`.
这个的优先级会高于 base 的设置.
```
/
 projects/
    app/
      moduleA.js
      moduleB.js
```
#### name
设置模块名称，主要用于模块的 id 生成。
#### version
设置模块版本，会体现在模块 id 中.
#### output
设置打包输出规则，具体参看 [SPM 配置详解之output篇
](https://github.com/seajs/spm/wiki/SPM-%E9%85%8D%E7%BD%AE%E8%AF%A6%E8%A7%A3%E4%B9%8Boutput%E7%AF%87)

### 通用配置
下面这些参数适用于任意情况

#### dist
设置打包后的模块部署的位置
#### with-debug
用于设置生成debug文件的名称规则， 默认是 'debug', 用户如果不需要产生debug文件可以设置为'' or false
#### source
用户指定模块的源

## spm upload
和 `spm build`类似
## spm deploy
和 `spm build`类似

## spm install
用户把源中的模块快捷的安装到本地，支持依赖下载, 具体用法如下:
```
var install = require('spm').getAction('install');
var options = {
    modules: ['gallery.jquery', 'arale.widget'],
    to: '/projects/temp'
};

install.run(options, function() {
    console.info('install success!');
});
```
具体 options 支持下面参数：
#### modules
需要install的模块名称, 会从源中查找对应的内容，一般有下面两种形式
1. gallery.jquery
2. gallery.jquery@1.7.2

#### force
强制更新

#### to
安装到那里

#### from
从那里获取模块信息，主要是设置源地址.

## spm init
初始化一个空项目.

```
var init = require('spm').getAction('init');
var options = {
    projectName: 'projectName', 
    base: '/project/modules'
};

init.run(options, function() {
    console.info('init success!');
});
```
具体 options 支持下面参数：
#### base
项目创建的目录地址.
#### projectName
项目名称，可选，如果没有设置的话，根据base的目录来作为项目名称, 比如 base为` /projects/module` 那项目名称为 module

## spm env
```
var env = require('spm').getAction('env');
var options = {
   clean: true,
   init: 'http://modules.seajs.org'
};

env.run(options, function() {
    console.info('install success!');
});
```
具体 options 支持下面参数：
#### clean
清除本地缓存，主要就是删除 `~/.spm/sources`下面的内容
#### init
从源中重新构建 `~/.spm/config.json` 配置文件。