### 一种表格型的数据结构，有行索引、列索引，可以看做公用一个所用的Series组成的字典

- 生成
  - 由字典直接生成，字典的值为等长的列表
    - data = {'state': ['Ohio', 'Ohio', 'Ohio', 'Nevada', 'Nevada'], 'year': [2000, 2001, 2002, 2001, 2002],
        'pop': [1.5, 1.7, 3.6, 2.4, 2.9]}
    - frame = DataFrame(data)
### [返回](pandas)