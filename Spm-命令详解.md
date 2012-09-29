SPM 主要有以下命令
主要分为两大类。

## 打包类
下面这个三个命令都是基于项目标准的配置文件进行打包，其中主要的行为是基于用户配置的package.json.
其中也支持几个命令行参数来改变默认打包的行为

### spm build
项目打包

### spm upload
项目打包，并把打包好的内容，部署到用户指定的源中.

### spm deploy
项目打包，并部署到源中和用户配置的服务器上.

## 功能类

### spm install
根据用户指定，把模块安装到本地.

### spm search
查找指定模块信息.

### spm transport

### spm env
用户本地spm 环境清理，主要用来清除本地缓存.

### spm server
启动一个源服务，用来进行多用户协同开发.

## 插件直接执行类
目前有些功能相对比较独立的插件，可以单独执行

### spm concat
合并文件， 目前此功能比较简单，就是简单的合并，和`cat`命令类似.
```
spm concat src/*.js --dest=all.js

```
### spm min
压缩指定目录的内容并输出到指定的目录
```
spm min src/*.js // 压缩src目录中的所有js, 并输出到dist目录
spm min src/**/*.js --dist=target // 压缩src目录中，并递归查询对应的子目录中的js文件，并输出到target目录

# 可以通过 dest启动压缩合并功能
spm min src/*.js --dest=all.js // 压缩src下面的所有文件，并合并产生all.js
```

### spm lint
使用jshint检查指定目录的代码
```
spm lint src/*.js
spm lint src/**/*.js
```
