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


### [Back](Python_Learning)