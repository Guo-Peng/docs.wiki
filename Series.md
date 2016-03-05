### Series为由一组数据和对应的索引所构成的数据  

- 生成
  - obj = Series([4,7,-5,3])  索引默认为0，n-1
  - obj2 = Series([4, 7, -5, 3], index=['d', 'b', 'a', 'c']) 
  - 直接通过字典来创建  sdata = {'Ohio': 35000, 'Texas': 71000, 'Oregon': 16000, 'Utah': 5000}   obj3 = Series(sdata)
     - 字典的键即为索引  有序排列  

- 索引(可以通过索引来选取一个或多个数据)
  - obj2\['a'\]    5
  - obj2\[1\]   7
  - obj2\[\['c', 'a', 'd'\]\]    c 3 /a -5 /d 6
  - obj2\[2:4\]     a  -5/c  3
  - 使用标签切片是包含末尾
```
obj2['a']     #5

obj2[1]       #7
标签数组索引
obj2[['c', 'a', 'd']]
c    3
a   -5
d    4
数组索引
obj2[[1,3]]
b    7
c    3
数字切片
obj2[2:4]
a   -5
c    3

使用标签切片是包含末尾
obj2['d':'a']
d    4
b    7
a   -5
```
  - 切片得到的只是视图，可以通过赋值来改变原来的数据
  - 支持bool数据进行过滤 obj2\[obj2 > 0\]
  - 运算  obj2 * 2     np.exp(obj2)
  - 可以看成一个定长有序字典
    - 'b' in obj2   True
  - index可以就地修改  obj.index = \['Bob', 'Steve', 'Jeff', 'Ryan'\]
    - 但index不可以改变 如    obj.index[1]= 'a'会返回异常  

- 重新索引
  - obj.reindex(arr) 会根据index对数据进行重排，某个索引不存在时引入NA
     - 使用method进行前向填充
        - obj3.reindex(range(6), method='ffill')
     - bfill/backfill  后向填充

- null 判断
  - np.isnull(obj)  返回各个值是否为na的一个Series
  - 或者obj.isnull()  

- 算术运算时，自动对齐索引，有一个只存在一个Series中的数据或者为NA时结果对应的为NA  

- 丢弃指定轴上的值
```
obj = Series(np.arange(5.), index=['a', 'b', 'c', 'd', 'e'])
obj.drop(['d', 'c'])
obj.drop('c')
```

### [返回](pandas)