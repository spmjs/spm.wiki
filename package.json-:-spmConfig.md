我们在打包的时候可以通过命令行参数的形式对 spm 的操作进行控制，也可以通过配置的方式进行。

```
"name": "module",
"version": "1.0.0",
"spmConfig": {
    "*": {
        "idRule": "{{moduleName}}",
        "with-debug": "",
        "throwErrorOnDepNotFound": true
    },
    "build": {
        "flag": "123",
        "src": "app",
        "to": "dist",
        "extra-resources":  ["src", "examples", "test"],
        "skip": "dependencies,min"
    },
    "deploy": {
        "to": "public/{{version}}/{{spmConfig.build.flag}}"
    }
}
  
```

## 选项含义
* extra-resources 可以打包额外的资源文件 @1.2.0
* skip build 的时候，可以跳过某些插件的执行 @1.4.0
* idRule 默认规则为 `{{root}}/{{name}}/{{version}}/{{moduleName}}`