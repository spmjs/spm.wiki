目前整个配置文件中最复杂的一个部分就是**output**配置，目前支持很多输出规则，而且也比较灵活，后续还会支持用户进行扩展。下面的内容会详细的说明具体的输出规则。

下面是一个基本含盖所有情况的配置:

```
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
      "new_arrayMerge.js": ["arrayMerge.js", "a.js", "b.js", "c.js"],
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
      "sites": "sites/**/*.js"
    }
}

```
下面就详细说明下具体的输出规则:

####  "new_arrayMerge.js": ["arrayMerge.js", "a.js", "b.js", "c.js"]
含义: 在dist目录输出new_arrayMerge.js, 文件内容是后面列出的内容

####  "localMerge.js": "."
含义: 在dist目录输出localMerge.js，其中localMerge.js必须存在与src中，文件的内容就是自己本身还和它在模块内的依赖.

####  "allMerge.js": "*"
含义: 和**.**类似，不过不光合并模块内的文件，还会合并依赖的全局模块.

