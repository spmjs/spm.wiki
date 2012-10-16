如果存在下面目录结构
```
// 目录结构
app/
  deploy/
  public/
    contact
      model
        m.js
      tmpl
        t.tpl
    core
      js
        util.js
        config.js
    config
      seajs.config
    main.js
```
文件相关内容如下:
```
// main.js

define(function(require, exports, module) {
  var m = require('./contact/model/m.js');
  var $ = require('$');
  var base = require('base');

  exports.say = function(id) {
    m.say();
    console.info($(id));
    console.info(base);
  };
});

// m.js
define(function(require, exports, module) {
  var tpl = require('../tmpl/t.tpl');
  var config = require('../../core/js/config.js'); 
  var utils = require('../../core/js/utils.js'); 
  
  exports.say = function() {
    utils.log('tpl----->' + tpl);
    utils.log('config--->', config);
  };
});

// utils.js
define(function(require, exports) {
    exports.log = function(str) {
        console.info('[log] ' + str);
    };
});

//t.tpl
<div>hello</div>

//seajs.config
seajs.config({
  alias: {
    $: 'jquery/1.7.2/jquery',
    base: '1.0.0'
  }
});

```

那么我们目前可以基于下面命令进行打包合并。首先我们看下我们的最基本的需求:
* 打包项目并部署到 deploy 目录中。
首先进入到app目录，然后执行下面命令:
```
spm deploy --src=public --output.main=. --global-config=public/config/seajs.config --local=deploy
```

打包后的结果如下
```
// 目录结构
app/
  deploy/
    public/
      main.js
      main-debug.js


// main-debug.js
define("public/core/js/config-debug", [], {
  name: 'config',
  version: '1.0'
});


define("public/core/js/utils-debug", [], function(require, exports) {
    exports.log = function(str) {
        console.info('[log] ' + str);
    };
});


define("public/contact/model/m-debug", ["../../core/js/config-debug", "../../core/js/utils-debug"], function(require, exports, module) {
  var tpl = '<div>hello</div>';
  var config = require('../../core/js/config-debug'); 
  var utils = require('../../core/js/utils-debug'); 
  
  exports.say = function() {
    utils.log('tpl----->' + tpl);
    utils.log('config--->', config);
  };
});


define("public/main-debug", ["./core/js/config-debug", "./core/js/utils-debug", "./contact/model/m-debug", "#jquery/1.7.2/jquery-debug", "#base/1.0.0/base-debug", "#class/1.0.0/class-debug", "#events/1.0.0/events-debug"], function(require, exports, module) {
  var m = require('./contact/model/m-debug');
  var $ = require('#jquery/1.7.2/jquery-debug');
  var base = require('#base/1.0.0/base-debug');

  exports.say = function(id) {
    m.say();
    console.info($(id));
    console.info(base);
  };
});

```
好了，下面就解释下上面命令涉及到的参数.
* src 指定打包的原文件目录
* output 指定模块输出规则, 目前的含义就是输出 main模块，并合并内部依赖。
* global-config 配置加载，可以加载一些配置被项目使用，具体的配置内容可以参看其他文档，不过为了方便用户我们也可以加载seajs.config内容，其中主要是会把alias和dependencies进行了映射.
* local 指定部署的目录，会把打包好的模块，按照id生成到指定的目录中去的。

其中还有几个参数需要说明下:

* root 模块的namespace,比如用户可以对整体的模块进行分类. 用户可以通过`--root=js`的形式来指定.

* name 由于我们执行打包的模块必须有一个名字，所以当没有发现name的配置时，如果配置了src会以src的内容作为name也就是相当于模块文件的根目录. 用户可以通过`--name=module` 来指定

* version 目前我们对于所有的模块都约定会有一个版本，用户可以通过`--version=1.0.0`来进行指定，这样会在模块id的中有体现，但是用户也可以选择无版本状态，这样生成模块id就会是`模块名称+模块文件的具体位置`.

* dist 打包后输出的位置. 默认执行目录下面的dist目录，用户可以通过`--dist=dist`进行指定. 需要注意的是打包后的文件是直接被存放到根目录中的，这样的文件是不能直接被seajs进行使用的，如果要使用seajs进行加载还需要把模块部署到和id进行对应的目录中去.
* source 可以指定本地源，用于读取依赖的模块信息. 这个参数和 deploy 的local有类似之处，在执行命令完成后，都会按照模块的id生成标准的模块内容.





 