package.json 位于模块的根目录下，提供模块的信息以及 spm 的打包配置。一个较完整的 package 文件看起来如下：

```
{
    "name": "ninja",
    "version": "1.0.0",
    "root": "#",
    "description": "description of ninja",
    "homepage": "http://example.com/project/ninja",
    "author": "name <name@email.com>",
    "license": "MIT",
    "parent": "../package.json",
    
    "sources": ["http://modules.seajs.org"],
    "devDependencies": {
        "base": "1.1.8",
        "overlay": "overlay/develop/overlay",
        "jquery": "1.7.2",
        "templatable": "widget/1.7.3/templatable"
    },
    
    "dependencies": {
        "overlay": "1.2.1",
        "jquery": "1.7.2",
        "templatable": "widget/1.7.2/templatable" 
    },
    "output": {
        "a.js": ".",
        "a-aio.js": "*", 
        "d.js": ["d.js"]
    },
    "repository": {
        "type": "git",
        "url": "https://github.com/name/ninja"
    },
    "tests": ["ninja", "ninja-model"],
    "bugs": {
        "email": "your@email.com"
        "url": "https://github.com/name/ninja/issues"
    }
}
```

#### 通用配置

- name: 模块名，只能包含小写字母数字和中划线。
- version: 版本号，由 3 组数字组成 major.minor.bugfix 。时版本号应该加上后缀 -dev，例如 1.1.3-dev。
- root: 模块的根目录名。如果一个模块 detect 设置了 root 为 handy，那么打包之后模块的 id 是： handy/detect/1.0.0/detect.js 。详细文档请查看 [[打包的id规则]]。
- description: 模块描述。
- homepage: 项目主页。
- author: 作者。
- license: 许可。
- parent: 父级配置文件，对于多个模块公共部分我们可以抽象一个公用的配置。

#### 开发时配置

- sources: 配置 [源](link-to-source-introduction)，可以指定多个。依赖的模块将从这些指定的源中进行查找。默认为 http://modules.seajs.org。
- devDependencies: {{1.描述}}。

#### 打包发布时配置

- dependencies: 模块依赖, 打包过程中据此进行依赖替换。可参考 [seajs.config](link-to-seajs-doc) 中的 alias 配置。
- output: 模块输出规则。如果不指定，将会把 src 里的文件全部 build 到 dist。详细说明参见 “[package.json 配置：output](link-to-output)”。
- repository: 源码仓库。
- tests: 测试用例。{{ 例子中的 ninja 什么的指向哪里？}}。
- bugs: bug 报告。

**注意** ：如果你的 repository 里有多个模块你应该指定一个 path：
    
```
"repository": {
    "type": "git",
    "url": "http:github.com/name.repo.git",
    "path": "path/to/your/module"
}
```