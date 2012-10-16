## spm

系统功能。

    spm [options]

### options

* -h --help : 打印帮助
* -v --version : 打印版本号

## spm build

构建 cmd 模块。

    spm build [options]

### options

* -v --verbose : 打印调试信息。
* --src : 设置需要处理的模块目录，默认是 **src**。
* --base : 可以指定任意目录执行打包程序。
* --gobal-config : 指定额外配置文件的加载。
* --dist : 指定打包后的文件存储目录。
* --source : 指定源服务，支持本地源和web源。
* --version : 指定模块的版本。
* --source-files : 可以指定需要处理的文件列表。
* --throwErrorOnDepNotFound : 如果依赖找不到的话，是否进行错误提示。
* --with-debug : 生成 Debug 文件的标示。默认为 **debug**。
* --encoding : 指定在进行文件处理时，涉及到的文件编码。 默认为**utf8**。
* --output : 通过命令行指定模块输出规则。

### examples
```
spm build // 默认执行打包程序。
spm build --src=app // 指定需要处理的模块目录。
spm build --global-config=../config.json // 加载额外的配置文件。
spm build --source=http://modules.seajs.org // 指定源服务。
```
## spm upload

构建 cmd 模块。并上传到指定的源服务中。

    spm upload [options]

### options
`spm build`的参数对于`spm upload`都适用。

* --only : 对当前目录处理好的模块文件执行 **upload** 操作，不会重新执行打包操作。

### examples
```
spm upload --only
```
## spm deploy

构建 cmd 模块。上传到指定的源服务中, 并把模块部署到指定的位置。

    spm deploy [options]

### options
`spm build`的参数对于`spm upload`都适用。
* --local : 可以指定本地部署。

### examples
```
spm deploy --local=../../public
```

## spm install

安装指定的 cmd 模块到本地。

    spm install [options]

### options
* --from : 指定从那里获取需要安装的模块，默认从用户配置的源中安装。
* -f --force : 如果发现已经安装需要的模块，是否强制覆盖。
* --to : 可以指定模块安装的目录。
* -v --verbose : 打印调试信息。
* --encoding : 指定文件处理编码，默认**utf8**

### examples
```
spm install jquery
spm install widget // 支持依赖下载.
spm install jquery@1.7.2
spm install arale.widget@1.0.2 // {{root}}.{{name}}@{{verison}}
```

## spm env

对 spm 本地环境进行清理。
```
spm env [options]
```
### options
* --clean : 清除本地缓存。

### examples
```
spm env --clean
```

## spm info
查找指定模块信息. 主要显示当前模块的版本信息，和子模块内容.

    spm info [module]

### examples
```
spm info jquery
spm info widget
spm info alipay.xbox
```

## spm transport
根据用户写的 transport文件，把一个非标准模块，转换为标准的CMD模块.

    spm transport [options] transport.js

### options
* -f --force : 是否对已经转换的内容进行覆盖。
* --dev : 是否获取开发版本。

### examples
```
spm transport jquery/transport.js
spm transport **/*.js // 批处理操作。
```

## spm server
启动源服务

    spm server [options]

### options
* -p --port : 指定 web 服务端口
* --proxy : 给此服务指定代理付服务，当模块在当前源中没有找到的话，回去代理服务中查询。
* -v --verbose : 打印调试信息。
* --encoding : 指定文件处理编码，默认**utf8**





