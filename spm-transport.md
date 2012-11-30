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

## 使用
```
spm build
spm upload
spm deploy
```
就是按照标准的模块项目执行就行了。

## 静态资源输出
资源文件的支持，目前的想法是通过增强**output**来完成
```
"output": {
  "a.swf": "http://path/{{name}}/{{version}}/a.swf"
}
```