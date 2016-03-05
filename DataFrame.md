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
### 算数运算及数据对齐
- 不完全重叠的DataFrame和Series进行算术运算，或者进行重新索引时会引入NA并不断传播
- 使用add方法并指定填充值
```
df1 = pd.DataFrame(np.arange(12).reshape((3, 4)), columns=list('abcd'))
df2 = pd.DataFrame(np.arange(20).reshape((4, 5)), columns=list('abcde'))
df1.add(df2, fill_value=0)
    a   b   c   d   e
0   0   2   4   6   4
1   9  11  13  15   9
2  18  20  22  24  14
3  15  16  17  18  19
```
- 可以使用fill_value参数的函数
  - add sub div mul reindex

- DataFrame与Series的运算
  - 将Series的索引匹配到DataFrame的列并沿着行一直传播下去
```
arr = np.arange(12.).reshape((3, 4))
arr-arr[0]
[[ 0.  0.  0.  0.]
 [ 4.  4.  4.  4.]
 [ 8.  8.  8.  8.]]
```
  - 有些列未能匹配则重新索引得到列并集后再进行运算
  - 匹配行索引并进行广播可加入参数axis=0
```
frame = pd.DataFrame(np.arange(12.).reshape((4, 3)), columns=list('bde'),
                     index=['Utah', 'Ohio', 'Texas', 'Oregon'])
frame.sub(frame['d'], axis=0)
        b  d  e
Utah   -1  0  1
Ohio   -1  0  1
Texas  -1  0  1
Oregon -1  0  1
```

### 函数应用及映射 
- numpy的元素级函数也能操作于DataFrame之上
- 使用apply方法来进行行列操作,默认axis=0即按列进行映射，axis=1为按行映射
```
frame = pd.DataFrame(np.random.randn(4, 3), columns=list('bde'),
                     index=['Utah', 'Ohio', 'Texas', 'Oregon'])
f = lambda x: x.max() - x.min()
frame.apply(f)
b    0.591371
d    1.508605
e    2.470022
dtype: float64
```
- 也可以使用applymap函数来进行元素级操作
```
f = lambda x: '%.2f' % x
frame.applymap(f)
            b      d      e
Utah    -0.34   1.06   1.26
Ohio    -0.52  -1.23   0.81
Texas    0.23   0.66  -0.83
Oregon  -2.23  -0.19  -0.01
```

### 排序及排名
- 使用sort_index()来对Series或者DataFrame的索引进行排序
```
frame = pd.DataFrame(np.arange(8).reshape((2, 4)), index=['three', 'one'],
                     columns=['d', 'a', 'b', 'c'])
frame.sort_index()
       d  a  b  c
one    4  5  6  7
three  0  1  2  3
```
  - 默认按列对行索引进行排序,axis=1则为对列索引进行排序
  - ascending=False则为降序排序
  - Series可以调用order方法对值进行排序，默认na值放到最后
  - 根据一个或多个列的值进行排序可以使用by参数 by=val 列的列表
- 使用rank对Series或者DataFrame的值进行排名，返回值为排名的对应的数据结构
```
frame = pd.DataFrame({'b': [4.3, 7, -3, 2], 'a': [0, 1, 0, 1],
                     'c': [-2, 5, 8, -2.5]})
frame.rank(axis=1)
   a    b    c
0  0  4.3 -2.0
1  1  7.0  5.0
2  0 -3.0  8.0
3  1  2.0 -2.5
   a  b  c
0  2  3  1
1  1  3  2
2  2  1  3
3  2  3  1
```
  - 使用ascending=False则来降序排名
  - 使用method方法来破坏数值相同的平级关系
    - 'average' 默认，为各个值分配平均排名
    - 'min' 使用整个分组的最小排名
    - 'max' 使用整个分组的最大排名
    - 'frist' 按照值出现的顺序进行排名






### [返回](pandas)