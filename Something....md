# Something little...

1.map可以支持多参数的函数，只要参数部分跟等长的多个序列即可
```
l1 = [1, 2, 3, 4]
l2 = [2, 3, 4, 5]
def add(a, b):
    return a + b
print map(add, l1, l2)
# 结果输出
[3, 5, 7, 9]
```
2.愉快的时间处理中转
- [sandglass](https://github.com/kzczencode/sandglass)

3.enumerate
- enumerate会将数组或列表组成一个索引序列。使我们再获取索引和索引内容的时候更加方便
```
l = ['a', 'b', 'c']
print [(index, word) for index, word in enumerate(l)]
# 结果输出
[(0, 'a'), (1, 'b'), (2, 'c')]
```

3.numpy
- ravel 将数组展开为一维
- vstack/r_ 将两个数组水平堆叠为一个数组
- hstack/c_ 将两个数组竖直堆叠为一个数组


### [Back](Python_Learning)