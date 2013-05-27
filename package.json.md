package.json 位于模块的根目录下，提供模块的信息以及 spm 的打包配置。一个较完整的 package 文件看起来如下：

```
{
    "name": "ninja",
    "version": "1.0.0",
    "license": "MIT", 
    "author": "name <name@email.com>",
    "homepage": "http://example.com/project/ninja",
    "description": "description of ninja",
    "bugs": {
        "email": "your@email.com",
        "url": "https://github.com/name/ninja/issues"
    },
    "root": "test",
    "repository": {
        "type": "git",
        "url": "https://github.com/name/ninja"
    },
    "tests": ["ninja", "ninja-model"],
    
    "sources": ["http://modules.spmjs.org"],
    "devDependencies": {
        "base": "arale/base/1.1.8/base",
        "overlay": "arale/overlay/develop/overlay",
        "jquery": "gallery/jquery/1.7.2/jquery",
        "templatable": "arale/widget/1.7.3/templatable"
    },
    
    "parent": "../package.json",
    "dependencies": {
        "overlay": "arale/overlay/1.2.1/overlay",
        "jquery": "gallery/jquery/1.7.2/jquery",
        "templatable": "arale/widget/1.7.2/templatable" 
    },
    "combine": {
        "all.js": ["a.js", "b.js", "http://***/c.js"]
    },
    "output": {
        "a.js": ".",
        "a-aio.js": "*", 
        "d.js": ["d.js"]
    },
    "plugins": {
        "deploy": "spm/alipay-deploy/1.0.0/deploy",
        "test": {
            "main": "spm/lifecycle/1.0.0/p1",
            "lifecycle": true
        }
    }
}
```

#### 通用配置

- name: 模块名，只能包含小写字母数字和中划线。
- version: 版本号，由 3 组数字组成 major.minor.bugfix 。尚在开发阶段时版本号应该加上后缀 -dev，例如 1.1.3-dev。需要手工修改，不支持根据规则自动变化。
- license: 模块使用的授权许可协议版本或者内容。
- author: 模块的作者。
- homepage: 模块的项目主页。
- description: 模块的描述。
- bugs: bug 问题 的反馈地址信息。javascript对象，可在对象中自定义除email、url等其他地址类型信息，比如电话、QQ等。

- root: 模块的根目录名。 设置了 root 为 handy 时，那么打包后的模块 id 是： handy/detect/1.0.0/detect.js 。
- repository: 源码仓库。
- tests: 测试用例。

#### 开发时配置

- sources: 配置 [源](link-to-source-introduction)，可以指定多个。依赖的模块将从这些指定的源中进行查找。默认为 http://modules.seajs.org。
- devDependencies: 开发时的模块依赖，仅需配置和 dependencies 不一样的选项。页面当中引用的 seajs 开启 debug 功能时，加载模块前会先读这个模块的 package.json，分析和获取依赖。这样每个模块可以管理自己开发时的依赖，不需要使用 seajs.config() 来统一配置。

#### 打包发布时配置

- plugins: 用户自定义生命周期，加载插件 [查看详情](https://github.com/spmjs/spm/issues/528)
- parent: 父级配置文件，对于多个模块公共部分我们可以抽象一个公用的配置。
- dependencies: 模块依赖, 打包过程中据此进行依赖替换。可参考 [seajs.config](link-to-seajs-doc) 中的 alias 配置。
- output: 模块输出规则。如不指定，则自动打包和模块同名的 js 及其模块内依赖。点此 [查看详情](https://github.com/spmjs/spm/wiki/package.json-:-output) 。
- combine: 模块预合并配置。[查看详情](https://github.com/spmjs/spm/issues/537).
- spmConfig: 命令行参数配置。点此 [查看详情](https://github.com/spmjs/spm/wiki/package.json-:-spmConfig)。

**注意** ：如果你的 repository 里有多个模块你应该指定一个 path：
    
```
"repository": {
    "type": "git",
    "url": "http:github.com/name.repo.git",
    "path": "path/to/your/module"
}
```