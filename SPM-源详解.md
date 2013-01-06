模块源是一个中央仓库，里面存放 tgz 格式的模块。它主要来共享模块，有了源只要用户提供模块的名称和版本，我们就能找到对应的模块了.
其中http://modules.spmjs.org 是我们默认提供的源服务，里面目前存放了目前比较成熟的 CMD 模块。 用户也可以根据我们提供的
`spm server`命令创建自己的源服务.

源的目录结构：

```
info.json             <--- 记录所有模块的信息
moment/
    moment.tgz
    info.json            <--- 该模块最近更新的时间，总共有哪些版本
    1.1.2/
        moment.tgz
        moment.js
        monment-debug.js
        src/
        package.json
jquery/
    jquery.tgz
    info.json
    1.7.2/
        jquery.tgz
        jquery.js
        jquery-debug.js
        package.json
```

源主要用于下面几个地方

### spm build
在用户打包中，如果依赖了相关模块，spm会从源中找到这些模块，并分析出相关依赖，添加到当前模块信息中，这样就可以在用户加载js的时候，避免反复的去请求依赖了，因为我们在打包过程中，已经计算好了全部依赖了.

### spm install 
我们可以从源下载相关模块到本地.
```
$ spm install gallery.moment
GET http://modules.spmjs.org/moment/1.2.1/moment.tgz
// spm会根据源中的info.json计算出最新的版本进行下载.

$ spm install gallery.moment@1.1.1
GET http://modules.spmjs.org/moment/1.1.1/moment.zip
```

### spm upload
当我们开发好一个模块，可以对外进行使用了，我们就可以使用这个命令把模块部署到源中(仅限于私有源，modules.spmjs.org这个源不能自动部署)
源服务会根据上传模块的信息把模块部署到正确的位置，并更新相关info.json信息.

## 搭建自己的源服务
这个其实很简单，找一个空目录执行
```
spm server -p 8000 --proxy=modules.spmjs.org
```
其中:
* -p 指定端口号，默认就是8000, 如果使用默认可以不使用此参数
* --proxy 有时候我们有多个源，而有些模块信息存放在其他源中，我们可以通过这个参数进行代理，当在本源中请求不到的时候，会从代理的源中去查找. 在上面我们执行了我们的中央源.
