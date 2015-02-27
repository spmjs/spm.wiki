现在你发现有一个优秀的前端模块在 [spmjs.io](http://spmjs.io) 上找不到，需要把它发布上来。

下面以 [echo](https://github.com/toddmotto/echo) 为例简要介绍如何迁移业界模块到 spmjs.io 上。

## 一、Fork！

二话不说，首先把这个仓库 fork 到你的仓库下，比如 https://github.com/spmjs/echo 。并把这个仓库 clone 到本地，方便下一步的修改。

我们不倾向于按照 `spm init` 的官方模板来改造业界模块，而只需要补充必要的信息就可以了，这样可以最小程度的保持和业界模块现有的目录接口和开发方式的兼容。

## 二、修改代码

spmjs.io 对模块代码的要求是必须为 CommonJS 规范。对于很多业界模块，一般的书写规范有以下几类：

1. CommonJS 的写法。

   比如 npm 上的前端模块和 [Component](https://github.com/component/component) 上的模块，它们的代码和 spmjs 完全兼容，不需要进行修改。

2. 类 UMD 的写法。

   比如 [jQuery](https://github.com/components/jquery/blob/9e2c56ed9f17e6b55de97ae64a3ed0cf17cd30d4/jquery.js#L17) 和 [underscore](https://github.com/jashkenas/backbone/blob/1dbe3ddf2f757b0f1a23e22ca5986b6e4a3fda90/backbone.js#L19)。这样的写法一般都是兼容于 CommonJS 环境的，所以也不需要修改。

3. 简单的闭包写法。

   比如 [essage](https://github.com/sofish/essage/blob/41eecf04e43d7f52f0af2714e29417d2b1dd5d56/src/essage.js) 这样，把接口暴露到全局变量下进行使用的方式。这样就需要有一些改动，把暴露全局变量改为 `module.exports = new Essage();` 这样。 

   通常来说，用 UMD 的方式来解决不同使用环境下的接口暴露问题会比较友好，因为这样改动可以兼容原来的使用方式。
   
   ```js
   // CommonJS
   if (typeof exports !== 'undefined') {
     module.exports = Obj;
   }
   // AMD
   else {(typeof define === 'function' && define.amd) {
     define(function() {
       return Obj;
     });
   }
   // Global
   else {
     window.Obj = Obj;
   }
   ```

4. 经典 AMD 的写法。

   指的是 `define(['jquery'], function(jquery) { ... });` 这样的源码书写方式，而且原仓库没有提供构建后的使用文件。不要尝试进行修改，建议放弃。

5. CMD 的写法

   指的是 `define(function (require, exports, module) { ... });` 这样的源码书写方式。去掉 define 包裹块即可。

现在按照上面的规则审视一下 [echo](https://github.com/spmjs/echo/blob/8d33ab912303ebea956dabf8ebf76bdcc020fcb8/src/echo.js)，可以发现它采用了 UMD 的写法，非常好，不需要任何修改。

## 三、补充 package.json

改造完源码后，需要在 package.json 中添加 spm 的相关字段，才可以发布到 spmjs.io 上。

1. spm.main

   入口文件，从根目录开始写起。对于 echo 来说：
   
   ```json
   "spm": {
     "main": "src/echo.js"
   }
   ```

2. spm.dependencies

   如果模块有依赖，需要添加相关的信息，你可以到 spmjs.io 查询相关的依赖模块的版本信息，或在命令行中运行 `spm info xxx` 进行确认。
   
   ```json
   "spm": {
     "dependencies": {
       "underscore": "1.6.0",
       "jquery": "1.10.1"
     }
   }
   ```

   并确保模块源码中有相关的 `require('jquery')` 语句。

3. spm.output

   如果有必须的样式/图片文件，可以用 output 属性进行指定。
   
   ```json
   "spm": {
     "output": ["style.css"]
   }
   ```

4. 补充其他信息。

   name 和 version 是必须的，name 必须和 spmjs.io 已有的模块名不同，version 则必须常用 `x.y.z` 这样的格式。

   其他信息如 `homepage`、`repository`、`keywords`、`description` 对于模块的信息完整度很重要，建议保持原仓库提供的信息。如果原来没有的话，可以酌情补充。

## 四、添加必要的 ignore 文件

对于现有仓库，有很多文件对于 spmjs.io 的包来说不是必须的，比如测试、演示和文档文件。我们可以通过添加这样的 [.spmignore](https://github.com/aralejs/position/blob/5b35c249717f0a59e79591b97f9119e161930320/.spmignore) 文件进行忽略，避免发布到 spmjs.io 上的包体积太大。

这是 echo 进行的改造：https://github.com/spmjs/echo/commit/24845729459c9dd1a24ff8033b418dd01541704c

## 五、发布

```bash
$ spm publish
```

如果提示没权限，请先 `spm login`。

这样，这个包就发布到 spmjs.io 上了：http://spmjs.io/package/echo.js

## 六、Pull Request

最后，我们希望把这些改动回推给社区，这样下次更新时，直接从作者的主干上操作就可以了。

1. 在自己仓库的页面上点击 `Pull Request` -> `New pull request`，进入比较页面：https://github.com/spmjs/echo/compare/toddmotto:master...master
2. 确认改动后，点击 `Create pull request`。在标题里填写 `Add spm support`，内容可以按照 https://github.com/spmjs/spm/issues/781 里提供的模板来写。
3. 点击右边的 `Create pull request`，这就成功的回推给原作者了。
4. 下面就是等待作者的回应，按照我们之前的经历，不同的开发者对于包管理有不同的理念，可能成功，也可能失败。你可以到 [向开源项目推广 spm 的汇总](https://github.com/spmjs/spm/issues/781) 反馈你的工作。

Echo 的示例：https://github.com/toddmotto/echo/pull/63

> 如果作者比较好说话，也可以酌情添加 `spm badge` 和 `spm install xxx` 的安装提示信息。
> ```
> [![spm package](http://spmjs.io/badge/zen)](http://spmjs.io/package/zen)
> ```

---

大功告成。如果你的 Pull Request 成功了，这个模块的后续维护就变得非常简单。只需要 clone 下官方仓库，并切换到对应的 tag 上，运行 `spm publish` 即可！

> 问：不需要 spm doc publish 吗？

> 答：业界的模块大多有自建的文档，不需要按照 spm doc 的文档格式来发布。