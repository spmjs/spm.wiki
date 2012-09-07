目前整个配置文件中最复杂的一个部分就是**output**配置，目前支持很多输出规则，而且也比较灵活，后续还会支持用户进行扩展。下面的内容会详细的说明具体的输出规则。

下面是一个基本含盖所有情况的配置:

```
...
{
    "name": "outputTest",
    "root": "",
    "version": "0.0.1",
    "dependencies": {
      "widget": "1.0.0",
      "jquery": "1.7.2",
      "$": "jquery/1.7.2/jquery"
    },
    "output": {
      "localMerge.js": ".",
      "allMerge.js": "*",
      "arrayMerge.js": ["arrayMerge.js", "a.js", "b.js", "c.js"],
      "excludeMergeA.js": {
        "includes": ".",
        "excludes": ["a.js"]
      },
      "excludeMergeB.js": {
        "includes": "*",
        "excludes": ["#widget/1.0.0/widget"]
      },
      "*": {
        "excludes": ["#jquery/1.7.2/jquery", "plugins/p2.js"]
      },
      "sites1": "sites/**/*.js"
    }
}
...
```