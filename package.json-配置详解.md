package.json 位于模块根目录下，提供模块的信息以及 spm 的打包配置。

一个完整的 package 看起来类似于下面这样的：

```
{
    "name": "ninja",
    "parent": "../package.json",
    "version": "1.0.0",
    "root": "#",
    "description": "description of ninja",
    "homepage": "http://example.com/project/ninja",
    "author": "name <name@email.com>",
    "repository": {
        "type": "git",
        "url": "https://github.com/name/ninja"
    },
    "bugs": {
        "url": "https://github.com/name/ninja/issues"
    },
    "license": "MIT",
    "dependencies": {
        "overlay": "1.2.1",
        "jquery": "1.7.2",
        "templatable": "widget/1.7.2/templatable"
    },
    "devDependencies": {
        "base": "1.1.8",
        "overlay": "overlay/develop/overlay",
        "jquery": "1.7.2",
        "templatable": "widget/1.7.3/templatable"
    },
    "tests": ["ninja", "ninja-model"],
    "output": {
        "a.js": ".", // 相当于把 a 的所有相对依赖打包成一个文件
        "a-aio.js": "*",  // 相当于把所有依赖模块打包成一个文件
        "d.js": ["d.js"]
    },
    "sources": ["http://modules.seajs.org"]
}
```

#### 必填项

*    name: 模块名只能包含小写字母数字和中划线
* version: 版本号由 3 组数字组成 major.minor.bugfix 开发时版本号应该加上后缀 -dev，例如 1.1.3-dev