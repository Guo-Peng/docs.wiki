### pickle/cPickle
- 将Python对象装化为文件或者字符串进而保存至文件或者进行网络传输
- 相当于java的序列化以及反序列化

1.dump/dumps
- dump接收一个文件句柄以及一个对象作为参数
```
import pickle

d = {'a': 1, 'b': 2}
with open('test', 'w')as f:
    pickle.dump(d, f)
```
- dumps接收一个对象作为参数并返回一个字符串
```
d = {'a': 1, 'b': 2}
d_str = pickle.dumps(d)
print d_str
```
2.load/loads
- load接收一个文件句柄并返回恢复后的对象
```
d_recover = pickle.load(open('test', 'r'))
print d_recover
```
- loads接收一个字符串返回恢复后的对象
```
d = {'a': 1, 'b': 2}
d_str = pickle.dumps(d)
print pickle.loads(d_str)
```
3.pickle/cPickle二者的操作一样，由于二者序列化后的字符串并不相同所以二者并不能混用，同时
cPickle是pickle的c语言编译版本故速度更快


### [Back](Python_Learning)
