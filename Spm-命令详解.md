SPM 主要有以下命令
主要分为两大类。

## 打包类
下面这个三个命令都是基于项目标准的配置文件进行打包，其中主要的行为是基于用户配置的package.json.
其中也支持几个命令行参数来改变默认打包的行为

### spm build
项目打包. 支持默认项目打包和任意目录结构打包，执行的过程有所不同，具体详情参看:
* [SPM build之默认目录结构](https://github.com/seajs/spm/wiki/SPM-build-%E4%B9%8B%E9%BB%98%E8%AE%A4%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84)
* [SPM build之任意目录结构](https://github.com/seajs/spm/wiki/Spm-build-%E4%B9%8B%E8%87%AA%E5%AE%9A%E4%B9%89%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84)

### spm upload
项目打包，并把打包好的内容，部署到用户指定的源中.
```
spm upload --only // 仅执行上传命令.
```

### spm deploy
项目打包，并部署到源中和用户配置的服务器上.
```
spm deploy --local=dist // 支持本地模块的部署. dist可以是本地任意目录.

spm deploy  // 部署到远程服务器, 通过ssh 来完成，需要一些配置
## 相关配置
# 在package.json增加服务器路径等相关信息
"deploy": {
    "#": "arale",
    "server": "dev",
    "host": "assets.dev.alipay.net",
    "path": "/home/dev/"
   }

# 在~/.spm/config.json中增加用户认证信息
 "servers": {
    "dev": {
        "user": "admin",
        "pass": "888888"
    }
  }
```

## 功能类

### spm install
根据用户指定，把模块安装到本地. 如果模块依赖的其他模块，也会把依赖的模块下载到本地.
```
spm install jquery
spm install widget // 支持依赖下载.
```

### spm search
查找指定模块信息. 主要显示当前模块的版本信息，和子模块内容.
```
spm info gallery.jquery
spm info arale.widget
```

### spm transport
根据用户写的 transport文件，把一个非标准模块，转换为标准的CMD模块，相关**transport**的语法例子可以参看:
http://modules.seajs.org/jquery/transport.js
http://modules.seajs.org/underscore/transport.js
```
spm transport jquery/
spm transport jquery/transport.js
spm transprort **/*.js // 批处理，transport的js文件，必须包含 **transport**.
```
### spm env
用户本地spm 环境清理，主要用来清除本地缓存.
```
spm env --clean
```

### spm server
启动一个源服务，用来进行多用户协同开发.默认是在**8000**端口开启一个web服务.
```
spm search -p 8002  // 指定端口
spm server --proxy=modules.seajs.org // 指定代理.
```

## 工具类
目前有些功能相对比较独立的插件，可以单独执行

### spm concat
合并文件， 目前此功能比较简单，就是简单的合并，和`cat`命令类似.
```
spm concat src/*.js --dest=all.js

spm concat a.js b.js --dest=ab.js

```
### spm min
压缩指定目录的内容并输出到指定的目录
```
spm min src/*.js // 压缩src目录中的所有js, 并输出到dist目录
spm min src/**/*.js --dist=target // 压缩src目录中，并递归查询对应的子目录中的js文件，并输出到target目录

# 可以通过 dest启动压缩合并功能
spm min src/*.js --dest=all.js // 压缩src下面的所有文件，并合并产生all.js

# 压缩 ab.js 到当前目录的 ab-min.js
spm min ab.js --dest=ab-min.js --dist=./
```

### spm lint
使用jshint检查指定目录的代码
```
spm lint src/*.js
spm lint src/**/*.js
```

## 辅助
### spm sources
对源的内容重新扫描，并生成相应的索引信息。
```
modules/
    gallery/
        jquery/
            1.8.2/
            1.8.3/
             info.json
        underscore/
             1.4.2/
             info.json
         info.json
    arale/
        widget/
            1.0.2/
            info.json
        info.json
    info.json

```
使用命令:
> 全部是在 modules 目录下面执行. 如果在内部执行，会产生副作用。所以需要注意.

```
spm sources  // 会更新全部模块信息。
spm sources gallery // 只更新 gallery 下面模块信息
spm sources arale/widget // 更新 arale 下面的 widget 信息
spm sources gallery/jquery/1.8.2 // 只更新 jquery/1.8.2/ 的模块信息
```