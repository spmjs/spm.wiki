目前整个配置文件中最复杂的一个部分就是**output**配置，目前支持很多输出规则，而且也比较灵活，后续还会支持用户进行扩展。下面的内容会详细的说明具体的输出规则。

下面是一个基本含盖所有情况的配置:

```
...
"output": {
    "*": {
        "excludes": ["#jquery/1.7.2/jquery", "n1.js"]
    },
    "name1.js": ".",
    "name2.js": ["n1.js", "n2.js"],
    "name3.js": {
         "includes": "*",
         "excludes": ["n1.js", "n2.js"]
    },
    "sites": "sites/*.js",
}
...
```
