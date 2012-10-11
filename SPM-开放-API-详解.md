目前SPM的核心功能已经支持nodejs的接口调用，下面是相关使用指南.

### spm build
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
具体 options 支持下面参数
* base
设置模块打包目录，对于标准模块，一般情况下只需要设置这一个参数就够了。 
* src
设置模块源文件目录，主要用于非标准目录结构. 用户可以通过这个参数指定需要打包模块的目录 `/projects/app`.
这个的优先级会高于 base 的设置.
```
/
 projects/
    app/
      moduleA.js
      moduleB.js
```
* name
设置模块名称，主要用于模块的 id 生成。
* version
设置模块版本，会体现在模块 id 中.
* dist
设置打包后的模块部署的位置
* with-debug
用于设置生成debug文件的名称规则， 默认是 'debug', 用户如果不需要产生debug文件可以设置为'' or false
* source
用户指定模块的源
* output
设置打包输出规则，具体参看 https://github.com/seajs/spm/wiki/SPM-%E9%85%8D%E7%BD%AE%E8%AF%A6%E8%A7%A3%E4%B9%8Boutput%E7%AF%87

### spm install
用户把源中的模块快捷的安装到本地，支持依赖下载, 具体用法如下:
```

```
### spm init

### spm info

### spm env
