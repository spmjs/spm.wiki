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
        "extra_resources":  ["src", "examples", "test"]
    },
    "deploy": {
        "to": "public/{{version}}/{{spmConfig.build.flag}}"
    }
}
  
```