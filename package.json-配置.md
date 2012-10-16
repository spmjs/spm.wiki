package.json 位于模块的根目录下，提供模块的信息以及 spm 的打包配置。一个较完整的 package 文件看起来如下：

```
{
    "name": "ninja",
    "version": "1.0.0",
    "description": "description of ninja",
    "homepage": "http://example.com/project/ninja",
    "author": "name <name@email.com>",
    "license": "MIT",
    "repository": {
        "type": "git",
        "url": "https://github.com/name/ninja"
    },
    "bugs": {
        "email": "your@email.com"
        "url": "https://github.com/name/ninja/issues"
    },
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
    "parent": "../package.json",
    "root": "#",
    "output": {
        "a.js": ".",
        "a-aio.js": "*", 
        "d.js": ["d.js"]
    },
    "sources": ["http://modules.seajs.org"]
}
```

#### 必填项
- name: 模块名，只能包含小写字母数字和中划线。
- version: 版本号，由 3 组数字组成 major.minor.bugfix 。时版本号应该加上后缀 -dev，例如 1.1.3-dev。

#### 推荐项

- description: 模块描述。
- homepage: 项目主页。
- author: 作者。
- license: 许可。
- repository: 源码仓库。
    如果你的 repo 里有多个模块你应该指定一个 path：
    
    ```
    "repository": {
        "type": "git",
        "url": "http:github.com/name.repo.git",
        "path": "path/to/your/module"
    }
    ```
- bugs: bug 报告。
- dependencies: 模块依赖, 打包过程中据此进行依赖替换。请参考 [seajs.config](link-to-seajs-doc) 中的 alias 配置。
- devDependencies: {{1.描述 2.与dependencies的区别}}。
- tests: 测试用例。{{ 例子中的 ninja 什么的指向哪里？}}。




#### 选填项

- parent: 可以指定继承的配置文件，对于多个模块公共部分我们可以抽象一个公用的配置。
- root: 模块分组， 比如可以根据业务的不同对模块进行分类。默认为 ""，第三方开发者不填 root。
- output: 模块输出规则。一个项目可以指定对外输出那些模块，其中如果缺少此配置，将 会把 src 里的文件 build 到 dist。详细说明参见 “[package.json 配置：output](link-to-output)”。
- sources: 指定 [源](link-to-source-introduction)，可以以数组形式指定多个。依赖的模块将从这些指定的源中进行查找。默认为 http://modules.seajs.org。

