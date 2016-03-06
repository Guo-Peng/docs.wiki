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
  - comment 用于将注释信息从行尾拆分出去的字符
  - parse_dates 尝试将数据解析为日期，默认为False。可以指定一组列名或列号，此时会将多个列组合再进行解析
  - keep_date_col 连接多个列作为日期解析时保留各个列，默认为False
  - converters 由列号/列名跟函数组成的字典，对该列应用该映射
  - dayfirst 解析有歧义的日期时将其看作国际格式(7/6/2012 -> June 7,2012)，默认为False
  - date_parser 用于解析日期的函数
  - nrows 需要读取的行数
  - iterator 返回一个TextParser以便逐块读取
  - chunksize 文件块的大小
  - skip_footer 需要忽略的行数(文件末尾算起)
  - verbose 打印解析器输出信息
  - encoding 用于unicode的文本编码格式
  - squeeze 数据解析后只有一列则返回Series
  - thousands 千分位分隔符 ','或'.'

### 数据写出
- to_csv 将数据写出至文本
   - sep 指定分隔符
   - index 是否输出index
   - header 是否输出列标签即header
   - cols 根据给出的列顺序输出数据列









### [返回](pandas)