### 修饰器  

1.无参修饰器
```
def decorator(func):
    def wrapper(*args, **kwargs):
        print 'calling the function: %s ...' % func.__name__
        return func(*args, **kwargs)

    return wrapper


@decorator
def print_n(n):
    print n


print_n(1)
```  
- 加上修饰后相当于调用 print_n = decorator(print_n) = warpper 来完成修饰过程此时如果打印函数的名字会惊奇的发现函数的名字已经改变
```
print print_n.__name__
wrapper
```
  - 解决该问题的办法是将wrapper函数的名称改为print_n的名称
```
from functools import wraps
# 在wrapper声明前
@wraps(func)
```
- 同时修饰器只在函数的声明阶段调用即只调用一次，下面是完整测试
```
from functools import wraps


def decorator(func):
    print 'decorating the function: %s...' % func.__name__

    @wraps(func)
    def wrapper(*args, **kwargs):
        print 'calling the function: %s ...' % func.__name__
        return func(*args, **kwargs)

    return wrapper


@decorator
def print_n(n):
    print n


# 看修饰构造语句的次数以及真正修饰的语句的次数
for x in xrange(2):
    print_n(1)
print '修饰后的print_n的名称: %s' % print_n.__name__

# 结果输出
decorating the function: print_n...
calling the function: print_n ...
1
calling the function: print_n ...
1
修饰后的print_n的名称: print_n
```
2.含参修饰器
- 如果在修饰时需要根据实际情况来添加参数，那么就需要在decorator外层再嵌套一个函数定义来完成
```
from functools import wraps


def muti_decorator(text):
    def decorator(func):
        print 'decorating the function: %s with parameter: %s...' % (func.__name__, text)

        @wraps(func)
        def wrapper(*args, **kwargs):
            print 'calling the function: %s ...' % func.__name__
            return func(*args, **kwargs)

        return wrapper

    return decorator


@muti_decorator('test')
def print_n(n):
    print n


print_n(1)
```
3.修饰的过程中可以引入变量到函数中，修饰结束后这个变量并不会消失这就是[闭包](Closure)



### [Back](Python_Learning)