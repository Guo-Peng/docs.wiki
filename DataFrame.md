#### 一种表格型的数据结构，有行索引、列索引，可以看做公用一个所用的Series组成的字典

### 生成
  - 由字典直接生成，字典的值为等长的列表,自动添加0到n-1的行索引
```
data = {'state': ['Ohio', 'Ohio', 'Ohio', 'Nevada', 'Nevada'], 'year': [2000, 2001, 2002, 2001, 2002],
        'pop': [1.5, 1.7, 3.6, 2.4, 2.9]}
frame = DataFrame(data)
```
  - 由Dataframe生成，可以指定columns index 结果按照指定的索引进行排序
```
frame2 = DataFrame(data, columns=['year', 'state', 'pop', 'debt'],
index=['one', 'two', 'three', 'four', 'five'])

       year   state  pop debt
one    2000    Ohio  1.5  NaN
two    2001    Ohio  1.7  NaN
three  2002    Ohio  3.6  NaN
four   2001  Nevada  2.4  NaN
five   2002  Nevada  2.9  NaN
```
   - 由嵌套字典生成时，外层键为列索引，内层键为行索引  

### 索引
- 通过索引获得的Series是源数据的视图，所有操作都会改变源数据，可以使用copy()来获取副本  

- 可以像字典一样通过索引获得一列的值，返回一个Series
  - frame2['state'] 或 frame2.year
- 也可以使用ix来获取行，返回一个Series
  - frame2.ix['three']
- 列可以通过索引并赋值的方式进行修改
  - frame2['debt'] = 16.5   frame2['debt'] = np.arange(5.)
  - 使用Series进行赋值时,会根据索引进行精确对应，其余为na
```
val = Series([-1.2, -1.5, -1.7], index=['two', 'four', 'five'])
frame2['debt'] = val

       year   state  pop  debt
one    2000    Ohio  1.5   NaN
two    2001    Ohio  1.7  -1.2
three  2002    Ohio  3.6   NaN
four   2001  Nevada  2.4  -1.5
five   2002  Nevada  2.9  -1.7
```
- __数组索引__
```
frame2[[1,2]]         # 或者 frame2[['state', 'pop']]
        state  pop
one      Ohio  1.5
two      Ohio  1.7
three    Ohio  3.6
four   Nevada  2.4
five   Nevada  2.9
```
- __切片索引__(数字切片 或者bool数组，选取的为行)
```
frame2[:2]   
     year state  pop debt
one  2000  Ohio  1.5  NaN
two  2001  Ohio  1.7  NaN

frame2[frame2['pop']>2]
       year   state  pop debt
three  2002    Ohio  3.6  NaN
four   2001  Nevada  2.4  NaN
five   2002  Nevada  2.9  NaN
```
- bool型DataFrame索引
```
data = pd.DataFrame(np.arange(16).reshape((4, 4)),
                    index=['Ohio', 'Colorado', 'Utah', 'New York'],
                    columns=['one', 'two', 'three', 'four'])
data[data > 5] = 0

          one  two  three  four
Ohio        0    1      2     3
Colorado    4    5      0     0
Utah        0    0      0     0
New York    0    0      0     0
```
- __索引字段ix__
```
data.ix[['Colorado', 'Utah'], [3, 0, 1]]
          four  one  two
Colorado     7    4    5
Utah        11    8    9
中括号内分别选取，行和列的标签，只有一个数字时选取行
对应的位置可以使用数组，bool数组，数字切片，标签切片(包含末尾)进行索引
```
- __索引总结__
```
obj[val]    选取单个或一组列，使用bool数组或者切片来得到行，或者使用bool型DataFrame来设置值
obj.ix[val]    选取单个或者一组行
obj.ix[val2,val2]    同时选取行和列   #使用obj[:,val]可以选取列，但过于麻烦，不适用ix进行选取更加高效
obj.xs(val,axis=0)  选取单行或单列，默认axis=0为选取列，选取行时需要指定axis=1
obj.iloc[val1,val2]  使用同ix
obj.get_value(tag1,tag2) 通过行标签和列表签来选取单个值
```
- 使用del来输出指定的列
  - del frame2['state'] 

### 重新索引  
- reindex可以修改行、列的索引或都修改，值传入一个数组则修改行
```
frame = pd.DataFrame(np.arange(9).reshape((3, 3)), index=['a', 'c', 'd'], columns=['Ohio', 'Texas', 'California'])
states = ['Texas', 'Utah', 'California']
frame = frame.reindex(index=['a', 'b', 'c', 'd'], method='ffill', columns=states)

   Texas  Utah  California
a      1   NaN           2
b      1   NaN           2
c      4   NaN           5
d      7   NaN           8
```
- 或者使用ix标签
```
frame = frame.ix[['a', 'b', 'c', 'd'], states]

   Texas  Utah  California
a      1   NaN           2
b    NaN   NaN         NaN
c      4   NaN           5
d      7   NaN           8
```
### 丢弃指定轴上的值
- 默认为行索引，丢弃列时需要指定axis=1
```
data = pd.DataFrame(np.arange(16).reshape((4, 4)),
                 index=['Ohio', 'Colorado', 'Utah', 'New York'],
                 columns=['one', 'two', 'three', 'four'])
data.drop(['Colorado', 'Ohio'])
data.drop(['two', 'four'], axis=1)
```
### 






### [返回](pandas)