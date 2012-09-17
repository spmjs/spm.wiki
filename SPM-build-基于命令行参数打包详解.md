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

那么我们目前可以基于下面命令进行打包合并.
首先进入到app目录，然后执行下面命令:
```
spm build --src=public -v --output.main=. -v --global-config=public/config/seajs.config --srouce=deploy
```

打包后的结果如下
```
// 目录结构
app/
  dist/
    main-debug.js
    main.js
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
上面的命令含义就是以**public**目录作为源码，然后会加载seajs.config作为我们的全局配置文件(主要是使用alias),然后会把用户指定的main模块进行合并, 合并规则是合并全部内部模块依赖.

其中还有几个参数需要说明下:

1. root 模块的namespace,比如用户可以对整体的模块进行分类.

2. name 由于我们执行打包的模块必须有一个名字，所以当没有发现name的配置时，如果配置了src会以src的内容作为name也就是相当于模块文件的根目录. 用户可以`--name=module` 来指定

3. version 目前我们对于所有的模块都约定会有一个版本，用户可以通过`--version=1.0.0`来进行指定，这样会在模块id的中有体现，但是用户也可以选择无版本状态，这样生成模块id就会是`模块名称+模块文件的具体位置`.

4. dist 打包后输出的位置. 默认执行目录下面的dist目录，用户可以通过`--dist=dist`进行指定. 需要注意的是打包后的文件是直接被存放到根目录中的，这样的文件是不能直接被seajs进行使用的，如果要使用seajs进行加载还需要把模块部署到和id进行对应的目录中去.

5. global-config 配置加载，可以加载一些配置被项目使用，具体的配置内容可以参看其他文档，不过为了方便用户我们也可以加载seajs.config内容，其中主要是会把alias和dependencies进行了映射.

6. source 源配置，在这个里面主要是用来生成模块的标准目录。





 