#Spm 0.7.x使用文档
目前spm为了更好的对[https://github.com/seajs/seajs/issues/242](CMD)规范下的模块更好的打包，目前在持续改进中。目前我们在arale项目中已经开始使用，后续我们会根据在使用过程中遇到的问题会不断的改进和调整。下面是目前做的一些改动

## 主要改动点

1. 和原有的spm做了兼容，代码也从分支合并到主干。
2. nodejs目前也只支持最新的**0.8.x**,所以大家需要升级下. 
3. 配置文件解析做了修改，原有存在项目中的spm-config.js的内容合并到了package.json中
4. 新增```spm deploy```代替了原有的spm dist， 目前需要注意的是打包目前只适用用arale, alipay, handy项目，业务系统的支持还在讨论中. 


### 安装说明


#### 下载最新的spm代码

```
git clone https://github.com/seajs/spm.git
```

```
npm install spm/ -g
```

#### 测试
```
spm -v // 0.7-dev
```

#### 使用
使用很简单，就是到具体项目目录下执行

```
spm build     // 编译当前项目(依赖替换，文件合并，文件压缩)，并把结果输出到当前项目下中的 build/dist目录
spm deploy     // 这个命令同时也会执行build 这个action. 安装当前项目，会把编译好的文件(项目自己的dist目录中的内容)安装到dist目录对应的位置.
```

### 配置文件

在整个工具中需要使用到下面几类配置文件.


#### package.json
这个配置文件主要记录项目的一些描述信息. 这个主要存在下面两类位置

`1. {projectDir}/package.json`
这个是在具体项目中配置的一些信息，比如模块名称和版本,alias,dist等信息,比如看我们widget项目的一个配置

```
{
    "version": "1.0",
    "name": 'widget',
    'dist': {
        'widget.js': 'default',
        'daparser.js': 'default',
        'templatable.js': 'default',
        'ast-printer.js': 'default',
        'auto-render.js': 'default'
    },
    'alias': {
        'base': 'base/0.9.16/base' // 在这里可以覆盖arale默认的配置
    },
    'alias-mobile': {
        '$': 'zepto/0.8.0/zepto'   // 如果这个组件可以在无线端使用,加上此配置后，会输出mobile版本的js
    }
};
```

其中我们的dist还支持文件合并和资源输出.

```
 "dist": {
        "switchable.js": ["switchable.js", "plugins/autoplay.js", "plugins/effects.js", "plugins/circular.js", "plugins/multiple.js", "const.js"],
        
        "sites": 'sites/*.js' // 会在diet目录下面生成sites目录，并把指定的内容copy过来.

        …..
  }
```

`2. .../(arale|alipay|cashier)/package.json`
这个主要是配置我们整体项目的一些信息，比如alias等。** 需要注意的是如果模块本身有些alias配置的话，一定要确定这个配置文件是否配置，如果也没有配置将会出现错误**

```
 // arale alias 
{
    alias: {
        // 外来模块
        '$': 'jquery/1.7.2/jquery',
        //'$': 'zepto/1.0.0/zepto',
        'jquery': 'jquery/1.7.2/jquery',
        'zepto': 'zepto/1.0.0/zepto',
        'underscore': 'underscore/1.3.3/underscore',
        'json': 'json/1.0.2/json',
        'handlebars': 'handlebars/1.0.0/handlebars',
        'moment': 'moment/1.6.2/moment',
        …..
 }
```

#### spm-config.js

这个主要配置spm打包的时候需要的一些全局信息， 现在配置的主要就是arale, handy的映射，后续可能会增加仓库等信息.

`1.  ~/.spm/spm-config.js` 如果在arale以外的项目进行打包，必须配置此文件

下面是一个类似的格式，他主要的内容是配置相关依赖项目的位置，在当前版本，由于我们没有服务器端的仓库，所以我们需要配置本地arale目录(也就是localDir这个配置)，以便在其他级别的项目中找到arale的相关信息.

```
define({
    "deps": {
        "arale": {
            "localDir": "/Users/kanghui/Projects/alipay-project2/arale", //配置arale项目物理地址
            "server": "https://github.com/alipay/arale/blob",
            "version": "master",
            "type": "arale"
        },
        "handy": {
            "localDir": "/Users/kanghui/Projects/alipay-project2/handy", //配置handy项目物理地址
            "server": "https://github.com/alipay/handy/blob",
            "version": "master",
            "type": "handy"
        }
    }
});
```


### 额外说明
1. 我们打包编译后所有模块的id都会被替换
```
define("#switchable/0.9.5/switchable-debug",
define("#switchable/0.9.5/switchable",
```
2. 所有的require的模块也会被替换，包括内部依赖，全局依赖，css依赖. 其中需要注意的就是对于模板我们会把它内联进来。作为一个内部字符串.

```
    var $ = require("#jquery/1.7.2/jquery-debug");
    var Widget = require("#widget/0.9.16/widget-debug");
    var CONST = require("#switchable/0.9.5/const-debug");
    var Effects = require("#switchable/0.9.5/plugins/effects-debug");
    
    require("alipay/xbox/0.9.2/xbox.css");
```
3. 对于模块依赖，我们会替换成全依赖，也就是会把依赖计算到最根部

```
define("#switchable/0.9.5/switchable-debug", ["#jquery/1.7.2/jquery-debug", "#widget/0.9.16/widget-debug", "#base/0.9.16/base-debug", "#class/0.9.2/class-debug", "#events/0.9.1/events-debug", "#base/0.9.16/aspect-debug", "#base/0.9.16/attribute-debug", "#widget/0.9.16/daparser-debug", "#widget/0.9.16/auto-render-debug", "#switchable/0.9.5/const-debug", "#switchable/0.9.5/plugins/effects-debug", "#switchable/0.9.5/plugins/autoplay-debug", "#switchable/0.9.5/plugins/circular-debug", "#switchable/0.9.5/plugins/multiple-debug"], 
```

4. 对于arale以外的项目，我们会给模块的id加上parent信息,比如

```
define("alipay/xbox/0.9.2/xbox-debug", [
```

### 详细命令
``` spm build -c ``` 项目打包并使用google closure来进行代码压缩.
    
```spm deploy -s ``` 部署项目到服务器，目前还不支持
    
```spm deploy -d``` 直接copy，不执行默认的build操作. 这个目前的作用主要就是由于google closure的压缩是异步的，如果我们压缩和部署同时执行的话，不会把压缩的文件copy到dist目录。所以我们可以先执行build, 然后在单独的执行部署操作.

### 风险点
1. 开启google closure压缩的时候，需要单独执行spm deploy -d. 
2. 如果js里面有中文的话，最好开启google closure。 默认的uglify压缩对中文处理有点问题.
3. 如果使用文件合并功能的话，可以参看下<https://github.com/seajs/seajs/issues/246>

### 常见错误
大家自己看下配置文件的规则。应该可以避免常见错误。






















