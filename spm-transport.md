目前 `spm transport` 是通过 **编译** 的方式，把我们需要 transport 的模块进行转换。目前 transport 项目就是一个标准的模块项目.
```
backbone/
    src/
        backbone.transport
    dist/
        backbone.js
        backbone-debug.js
    package.json
```

## 语法
### package.json
按照标准的模块配置来，其中大部分内容可以从原始的项目中copy 过来。需要注意的就是 root 和 output 配置

```js
"root": "gallery",
"output": {
  "backbone.js": "."
}
```
### transport
直接看代码吧
```js
define(function(require, exports) {

  var previousUnderscore = this._;
  var previousJQuery = this.jQuery;
  this._ = require('underscore');
  this.jQuery = require('$');

  // @include https://raw.github.com/documentcloud/backbone/{{version}}/backbone.js

  this._ = previousUnderscore;
  this.jQuery = previousJQuery;
});

```
很简单，目前主要就是通过 `// @include` 这个语法，把需要的代码加载进来。然后对应的 url 中可以配置变量，变量的内容会从 package.json 中读取。

### 包含压缩文件项目的 transprot  @1.5.1 新增
有些第三方模块比如 jquery, async 已经包含了压缩文件，而且他们的压缩文件的生成有自己的定制规则，对于这种模块我们就没有必要在对他们进行压缩了，为了让 spm 识别这种模块，对于这种方式的模块书写方式有所不同.
```
define(function(require, exports, module) {
  // @srcUrl https://raw.github.com/caolan/async/v{{version}}/lib/async.js
  // @minUrl https://raw.github.com/caolan/async/v{{version}}/dist/async.min.js
});
```
上面的是 async 模块。我们通过 @srcUrl, @minUrl 来标明这个模块自身已经包含压缩过的文件，这样我们 spm 创建压缩模块的时候就会从指定的 minUrl 来进行读取，而不是重新进行压缩.

## 使用
```
spm build
spm upload
spm deploy
```
就是按照标准的模块项目执行就行了。

## 静态资源输出
资源文件的支持，通过增强**output**来完成
```
"output": {
  "a.swf": "http://path/{{name}}/{{version}}/a.swf"
}
```

## css 资源输出
目前可能还有 css 这些标准模块的文件进行支持，比如下面这种形式
```
"output": {
  "a.css": "http://path/{{name}}/{{version}}/a.css",
  "b.js": "http://path/{{name}}/{{version}}/b.js"
}
```

## 插件过滤
由于有些模块可能项目转换后不符合我们的模块要求，然后在执行我们某些插件的时候会产生错误，所以可以
```
spm upload --skip=dependnecies
```
这样就可以跳过这个依赖分析的插件。
> mocha 这个模块就是因为代码中自己实现了 require 的逻辑，如果使用我们的 dependnecies 对这个模块进行分析，就会产生错误。
