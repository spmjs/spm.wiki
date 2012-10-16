package.json 位于模块的根目录下，提供模块的信息以及 spm 的打包配置。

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


### 必填项：

- name: 模块名，只能包含小写字母数字和中划线。
- version: 版本号，由 3 组数字组成 major.minor.bugfix 。时版本号应该加上后缀 -dev，例如 1.1.3-dev。

### 推荐项：

- license: 请务必注明，以方便他人确认是否可用
- dependencies: 你依赖的模块有哪些, 这个在打包过程中会进行依赖替换，和seajs.config中的alias比较相像.
- description: 描述你的模块
- author: 作者信息
- repository: 项目地址
- bugs: 如果有 bug，别人应该去哪里向你提 bug
- tests: 测试用例

#### repository

如果你的 repo 里有多个模块你应该指定一个 path

```
"repository": {
    "type": "git",
    "url": "http:github.com/name.repo.git",
    "path": "path/to/your/module"
}
```

#### bugs

如果你还想用 email 的话：

```
"bugs": {
    "email": "your@email.com",
    "url": "https://github.com/name/repo/issues"
}
```

### 选填项

- root: 默认为 ""，第三方开发者不填 root。
- output: 默认无合并，将 src 里的文件 build 到 dist。
- sources: 源，你的依赖模块从哪里查找，可以配置多个源，默认指向 http://modules.seajs.org, 用户可以搭建自己的源服务。
