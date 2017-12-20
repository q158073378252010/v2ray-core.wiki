# linux
预编译版本中包含以下几个可执行文件

1、**v2ray** ——主要文件

使用方法：`v2ray -config=file_path -format=file_format`

   `file_path`：可以是相对路径。默认是与 v2ray 相同路径下，名为config.json的文件。

   `file_format`：可以使用 pb 和 json 两个。默认为 json

2、**v2ctl** ——配置文件转换工具

使用方法：`v2ctl config < file_format_path-1 > file_format_path-2` _#注意不要漏掉符号_ “ < ” 和 “ > ”

**`file_format_path-1`**：该处应该填写 json 文件的文件路径

**`file_format_path-2`**：该处应该填写 pb 文件的文件路径