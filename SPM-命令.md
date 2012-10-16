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




