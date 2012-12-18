把模块打包产生的 dist 文件部署到指定的位置。目前支持本地部署和服务器部署.
> spm build 只是把模块打包后，直接放到 dist 目录。而打包后的模块如果需要被使用，是需要部署到对应的目录中的，比如 arale/widget/1.0.0/widget.js

## 本地部署
```
spm deploy --to=public
spm deploy --to=../public
```
执行上面命令就会把模块部署到对应的目录中。

## 服务器部署
我们目前的服务器部署仅支持 ssh的方式。如果需要使用此方式，需要在 `~/.spm/config.json` 中添加下面配置。下面的配置基本覆盖了所有情况.
```json
"deploy": {
   "default":{
       "path": "/home/admin/wwwroot/assets/",
       "host": "assets.dev.alipay.net",
       "username": "admin",
       "password": "alipaydev",
       "port": "22"
   },
   "h11":{
       "host": "assets.h11.alipay.net"
   },
   "h22":{
       "path": "/home/admin/wwwroot/assets/static/",
       "host": "assets.h22.alipay.net"
   },
   "local":{
       "host": "local",
       "path": "../projects/sea-modules"
   }
}
```
其中default, h11, h22, local 表示四个部署模块，h11 和 h22 中不全的信息会到 default 中补全。也可以自己写全。local 默认是本地部署，所以不会从 default 中进行信息补全.
```
spm deploy
spm deploy --to=h22
spm deploy --to=h11, h22
spm deploy --to=local
spm deploy --to=abc
```
* 第一种: 默认会使用 **default** 的配置
* 第二种: h22 可以被匹配，所以只会部署 h22 的配置
* 第三种: 我们可以支持同时部署2台服务器
* 第四种: 如果本地模块也经常部署的话，我们也可以直接配置进来。也就是上面看到的 local 模块

> 1. local 是关键字，只有 key 为 local 的配置才不会从 default 中进行信息补全，所以如果要配置本地部署，只能用 local
> 2. 目前只支持一个本地部署模块。

* 第五种: 由于无法匹配，目前会根据用户不同的配置产生不同的结果.

> 1. 如果用户没有配置 local ，那么会把 to 直接转换成本地部署的地址，也就是标准的本地部署流程。
> 2. 如果用户配置了 local, 那么说明整体配置信息是全的，所以会产生警告，不会进行部署。

## 统配部署
为了简化一些部署配置，我们也支持部分的变量替换. 此功能是通过额外的插件完成的，具体的使用参看 https://github.com/spmjs/plugin-alipay-deploy
```json
"deploy": {
    "{{hole}}": {
        "host": "assets.{{hole}}.alipay.net"
    }
}
```
当插件配置到 spm 中后，如果用户执行 
```
spm deploy --to=p123
```
当 p123 无法匹配到 deploy 中的配置项时，会根据 {{hole}} 配置产生下面配置
```json
"p123": {
    "host": "assets.p123.alipay.net"
}
```
然后进入正常的部署流程。

> TODO 是不是如果用户`--to=./public` 这种比较明显的本地路径，我们还是直接进入本地部署。