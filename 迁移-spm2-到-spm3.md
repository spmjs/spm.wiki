## DEMO

以 [anima-widget](https://github.com/animajs/widget/tree/commonjs) 为例。

* [commit diff](https://github.com/animajs/widget/commit/024defa162c5cac80d440e6c8bfbea9de8ce375d?w=1)
* 视频: youku 转码中

## 迁移步骤

### 安装 spm3

```bash
$ npm install spm@ninja -g
```

### 修改 package.json

1. 合并 family 到 name，例如：

    ```javascript
    // 修改前
    "name": "widget",
    "family": "anima"
    
    // 修改后
    "name": "anima-widget"
    ```
    
2. 修改 spm.output 为 spm.main，注意 spm.main 需为字符串

    ```javascript
    // 修改前
    "output": ["src/widget.js"]
    
    // 修改后
    "main": "src/widget"
    ```
    
    这里更推荐的做法是在根目录建立 `index.js`，package.json 里设 `"main": "index.js"`，然后 index.js 里 `module.exports = require("./src/widget");`
    
3. 修改 spm.alias 为 spm.dependencies，注意 dependencies 的格式为 `"{{name}}": "{{version}}"`

    ```javascript
    // 修改前
    "alias": { "base": "anima/base/1.1.0/base" }
    
    // 修改后
    "dependencies": { "anima-base": "1.1.0" }
    ```

### 修改源文件，通常只要做两点修改

1. 去 define 封装

    ```diff
    - define(function(require, module, exports) {
      ...
    - });
    ```

2. 如果有依赖其他 package，注意下依赖的 package 是否有修改 **name**，比如：

    ```javascript
    // 修改前
    var base = require('base');
    
    // 修改后
    var base = require('anima-base');
    ```

### 登陆 spm 并发布

```bash
# 需在 http://spmjs.io/ 登陆，取得 token
$ spm login

# 发布
$ spm publish
```

## 参考链接

* [spm@3x package.json 详解](http://spmjs.io/documentation/package.json)
* [spm@3x difference From spm@2.x](http://spmjs.io/documentation/difference-from-2.x)
* [spm@3x 官网](http://spmjs.io/)
* [spm@3.0 和 spmjs.org 的未来](https://github.com/spmjs/spm/issues/718)