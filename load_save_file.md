### 读取文本数据 
- 读取函数 
  - read_csv  默认分隔符为,
  - read_table 默认分隔符为 \t
  - read_fwf 读取定宽列数据 无分隔符
  - read_clipboard 读取剪贴板中的数据
- 函数选项
  - path 文件位置
  - sep/delimiter 字段分隔符，可以为正则
  - header 用作列名的行号，默认为0 第一行，没有则设置为None
  - index_col 用作行索引的列编号或列名，多个则为层次化索引
  - names 列名列表
  - skiprows 需要忽略的行的编号列表
  - na_value 用于替换NA的值，可以为字典，其中键为列名
  - comment 用于








### [返回](pandas)