#Spm 0.8.x使用文档
目前spm为了更好的对 [https://github.com/seajs/seajs/issues/242](CMD) 规范下的模块更好的打包，目前在持续改进中。目前我们在arale项目中已经开始使用，后续我们会根据在使用过程中遇到的问题会不断的改进和调整。下面是目前做的一些改动

## 主要功能点

1. ```spm build``` 根据配置文件[https://github.com/seajs/spm/wiki/package.json](package.json)对项目打包。具体的过程可以看考 #151

2. ```spm server``` 启动源服务. 我们目前在项目打包阶段会对依赖的模块进行分析，目前通过这个服务，我们可以把打包的模块存储在此也可以从它里面读取需要的模块.

3. ```spm search``` 模块查询. 输出模块名称可以查询模块的整体的信息.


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
spm -v // 0.8-dev
```

#### 使用
使用很简单，就是到具体项目目录下执行

```
spm build     // 编译当前项目(依赖替换，文件合并，文件压缩)，并把结果输出到当前项目下中的 dist目录

```

### 配置文件

在整个工具中需要使用到下面几类配置文件.


#### package.json
这个配置文件主要记录项目的一些描述信息. 这个主要存在下面两类位置

`1. {projectDir}/package.json`
这个是在具体项目中配置的一些信息，比如模块名称和版本,dependencies,output等信息,比如看我们widget项目的一个配置

```
{
    "version": "1.0",
    "name": 'widget',
    'output': {
        'widget.js': '.',
        'templatable.js': '.'
    },
    'dependencies': {
        'base': 'base/0.9.16/base' // 在这里可以覆盖arale默认的配置
    }
   
};
```
更多的配置选项参看[https://github.com/seajs/spm/wiki/package.json](package.json).

`2. .../(arale|alipay|cashier)/package.json`
这个主要是配置我们整体项目的一些信息，比如dependencies等。子模块可以选择继承和覆盖此配置中的配置.

```
 // arale 
{
    dependencies: {
        // 外来模块
        '$': '$',
       
        …..
 }
```

#### config.json

这个主要配置spm打包的时候需要的一些全局信息， 现在配置的主要就是源服务的配置

`1.  ~/.spm/config.json` 如果用户没有配置此文件，在第一次执行Build的时候会初始化一个默认的.

下面是具体的内容.很简单.

```
{
  sources: ['arale.alipay.im:8000']
}
```
### 额外说明
1. 我们打包编译后所有模块的id都会被替换
```
define("#switchable/0.9.5/switchable-debug",
define("#switchable/0.9.5/switchable",
```
2. 所有的require的全局模块会被配置的dependencies的信息进行替换。其中局部模块不会被替换. css和tpl会根据用户的配置选择是否进行代码内嵌.
其中我们还支持保留关键字，比如我们在dependencies里面配置```$: '$'```表明这个依赖的模块需要通过在页面中进行解析，spm不会对他做任何处理.
```
    var $ = require("$");
    var Widget = require("#widget/0.9.16/widget-debug");
    var CONST = require("./const-debug");
    var Effects = require("./plugins/effects-debug");
 
```
3. 对于模块依赖，我们会替换成全依赖，也就是会把依赖计算到最根部

```
["./const-debug", "./plugins/effects-debug", "./plugins/autoplay-debug", "./plugins/circular-debug", "./plugins/multiple-debug", "$-debug", "#widget/0.9.16/widget-debug", "#base/0.9.16/base-debug", "#events/0.9.1/events-debug", "#class/0.9.2/class-debug"],
```

4. 对于arale以外的项目，我们会给模块的id加上额外的的信息,来区别生态圈中的模块。增加的内容就是我们在配置文件中的```root: 'alipay'```选项.

```
define("alipay/xbox/0.9.2/xbox-debug", [
```

### 详细命令
``` spm build -c ``` 项目打包并使用google closure来进行代码压缩.
    
```spm server -p 8001 -r alipay  ``` 把当前目录作为源服务的物理目录，并开启8001端口，并会增加额外的alipay(root) 目录保存这些模块.
    

### 风险点
1. 如果js里面有中文的话，最好开启google closure。 默认的uglify压缩对中文处理有点问题.


### 常见错误
大家自己看下配置文件的规则。应该可以避免常见错误。





















