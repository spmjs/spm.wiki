#安装模块
目前支持从源和 github 仓库进行模块安装

## 从源安装 
```
spm install seajs
spm install arale.base
spm install gallery.jquery
```
默认会安装最新的稳定版模块，如果需要安装正在开发中的没有发布的模块:
```
spm install arale.base --unstable
```
我们也可以指定需要安装模块的版本
```
spm install gallery.jquery@1.8.2
spm install seajs@1.3.0
```
我们也可以指定安装目录，默认是安装在当前目录下的 sea-modules 目录中。
```
spm install arale.base --to=../public
```

### 注意事项
1. seajs 是一个特殊的模块，只有这一个模块没有 root, 其他任何模块都需要指定 root.
2. spm 会自动检查模块的依赖进行安装。

## 从 github 仓库进行模块安装
```
spm install aralejs/widget
spm install aralejs/autocomplete/0.9.0
```
如果模块在仓库打有tag，我们也可以安装上面的格式，指定模块的版本。

### 注意事项
1. 使用此方法，仓库中的模块必须是标准的 CMD 模块。
2. 这种方式实际上只是把仓库中的 dist 目录中的文件，按照 package.json 提供的内容，安装到对应的目录中。
