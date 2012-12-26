目前压缩设置分为两部分:

## 压缩工具的选择
```
spm build --compressor=yui  // 使用 yuicompressor 
spm build --compressor=closure // 使用 google closure
spm build  // 使用 uglifyjs
```

## 压缩参数的配置
目前只支持 yui 和 uglifyjs 的参数配置

### yui 的压缩
```
spm build --compressor=yui --compress-options=v,nomunge
```
具体参数配置可以参看 http://developer.yahoo.com/yui/compressor/

### uglifyjs 压缩
```
spm build --compress-options=reserved,beautify
```
具体参数配置可以参看 https://github.com/mishoo/UglifyJS2
> source_map 现在还暂不支持.