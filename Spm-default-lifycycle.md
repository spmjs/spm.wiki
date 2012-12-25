spm 在开始设计的时候就以便于扩展作为设计思想，而目前的插件体系主要是用于在项目打包过程中，目前在SPM核心中已经内置了以下插件，后续使用者也可以通过配置的方式来扩展插件集合. 目前插件按照项目的生命周期进行了分组，下面就是基本的信息。

### js
```js

module.exports = [{
    'clean': ['clean']
}, {
    'resources': ['resources'] // 代码输出到build目录.
}, {
    'compile': ['coffee', 'less', 'transport'] // 代码编译.
}, {
    'analyse': ['lint','dependencies', 'depCheck'] //依赖分析.
}, {
    'preBuild': ['tpl', 'css'] // 代码模块规范化.
}, {
    'output': ['output'] // 合并输出.
}, {
    'build': ['min', 'install', 'zip'] // 代码压缩和本地缓存.
}, {
    'upload': ['pack', 'upload'] // 代码上传源.
}, {
    'publish': []
}, {
    'deploy': ['deploy'] // 代码部署.
}];

```

### css
```
module.exports = [{
    'clean': ['clean']
}, {
    'resources': ['resources'] // 代码输出到build目录.
}, {
    'compile': ['less'] // 代码编译.
}, {
    'analyse': ['lint'] //依赖分析.
}, {
    'output': ['output'] // 合并输出.
}, {
    'build': ['min', 'install', 'zip'] // 代码压缩和本地缓存.
}, {
    'upload': ['pack', 'upload'] // 代码上传源.
}, {
    'publish': []
},{
    'deploy': ['deploy'] // 代码部署.
}];

```

### package
```
module.exports = [{
  'build': ['build_all']
}, {
  'upload': ['build_all']
}, {
  'deploy': ['build_all']
}];

```
### template
```
module.exports = [{
  'output': ['output_all']
}, {
  'build': ['install']
}, {
  'upload': ['pack', 'upload']
}];
```

