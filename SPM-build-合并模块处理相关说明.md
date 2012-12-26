spm build 打包支持模块的合并，目前对于合并模块的使用有些误解，在这里统一说明下。

### 为什么需要合并？
* 代码的开发和维护
在开发的时候，我们可以根据整体模块的特性，内部拆分成多个子模块，然后在开发完成后，可以合并成一个或多个模块对外提供服务，比如我们arale中的 [widget](https://github.com/aralejs/widget/tree/master/src)
他内部其实有4个模块，但是对外的只有2个模块:
```
widget/
    src/
       widget.js
       autoRender.js
       daparser.js
       templatable.js

# package.json
"output": {
    "widget.js": ".",
    "templatable.js": "."
}

```
这种情况其实可以认为就是一个外观模式，用户只需要关心widget提供的接口即可，具体daparser和autoRender在使用widget的时候是不需要关心的。

* 优化模块页面请求
在有些情况下我们可能希望减少页面的 http 请求次数，正常情况下不合并这些模块的话，那们这个模块加载完成后，还是会发起新的请求去加载这些外部模块的。这个时候我们就可以通过配置把外部模块也合并进来，比如 jquery, underscore这些都是可以的。
```
"output": {
    "module.js": "*"
}
```
这样打包出来的module.js里面讲包含他的所有依赖，不过前提是在 module.js 的代码中对 jquery 这些模块有显示的依赖.
```
var $ = rquire('jquery');
var widget = require('widget/1.0.2/widget');
```

**基本也可以归结为一个目的，减少页面请求.**

### 有那些合并规则？
可以参看 https://github.com/seajs/spm/wiki/SPM-%E9%85%8D%E7%BD%AE%E8%AF%A6%E8%A7%A3%E4%B9%8Boutput%E7%AF%87

### 合并模块的调用
其实如果我们对合并模块按照使用widget这种方式，其实是没有什么问题的。比如:
```
seajs.config({
  "alias": {
     "widget": "widget/1.0.2/widget"
   }
})

seajs.use('widget', function(Widget) {
    console.info(Widget);
)};
```
但是还有更多的情况下，我们对于合并模块的目的就是减少页面请求，这个时候我们我们可能有这种需求，比如加入有下面一个合并模块：
```
#test/1.0.0/module
define('#jquery/1.7.2/jquery', [], function(){...
define('#widget/1.0.2/widget', ["#base/1.0.1/base-debug", "#class/1.0.0/class-debug",...
define('#test/1.0.0/subModuleA', [], function(){...
define('#test/1.0.0/subModuleB', [], function(){...
define('#test/1.0.0/module', ['./subModule'], function(){...
```
在页面中正常使用module这个模块用法如下:
```
seajs.config({
    alias: {
        module: "#test/1.0.0/module"
    }
});

# 调用
seajs.use('module', function(mod){
   console.info(mod);  // 可以正确的拿到mod
});
```
但是, 其实有很多人还有一起需求，我们需要widet, 需要subModuleA怎么办呢？ 有很多直觉的用法是
```
seajs.use(['widget/1.0.2/widget', 'test/1.0.0/subModuleA'], function(widget, a) {

});
```
如果这样执行的话，我们就会看到文件请求不到，因为如果通过id映射到的模块，线上并不存在，因为我们只是发布了 module 这个模块，widget和subModuleA是存在于module中的。
 那么我通过map把widget, subModuleA都映射到 test/1.0.0/module 上行？ 看运气，为什么？因为seajs有一个约定， **就是如果你请求的模块是合并模块，当请求模块的 url 和模块本身解析的出来的不一致。遇到这种情况时，seajs 会默认把第一个模块作为整个合并模块的主模块进行返回。**
所以这种需求的前提就是必须先把module.js这个模块给加载下来，然后才可以访问他合并的模块，一般有两种方式

* script 直接把合并的代码script到页面中，然后在其后面就可以随意使用`seajs.use`了
* 推荐做法
```
seajs.use('module', function(){
  seajs.use(['test/1.0.0/subModuleA', ['widget/1.0.2/widget'], function(subModuleA, Widget) {
      // 可以访问subModuleA 和 Widget 了.
  });
});
```