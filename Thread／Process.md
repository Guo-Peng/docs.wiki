### 线程安全使用from Queue import Queue 
```
import threading  
lock = threading.Lock()  
lock.acquire()
do something
lock.release()
```  
### 进程安全使用from multiprocessing import Queue  
```
# Lock
from multiprocessing import Lock
lock = Lock()  
lock.acquire()
do something
lock.release()
# Process Queue
# 由于非parent-child进程间不能通过传递queue来进行通信
# 1.使用manager
from multiprocessing import Manager
manager = Manager()
queue = manager.Queue()
# 取出结果
while not queue.empty():
    print queue.get()
# 2.定义一个全局的queue
# 3. Manager 中collection dict list 使用
# 直接赋值给Manager的容器时，该容器是改变的，但对容器中的可变对象进行操作时，容器是不变的
# 要改变容器中的可变对象只能通过给容器赋值的方法
manager = Manager()
l = manager.list()
d = manager.dict()
# 进程执行函数中
d.setdefault('a',[]) #可以
l.append([1]) # 可以 

d.setdefault('a',[]).append(1) #　无效
l[0].append(2) # 无效

list = l.pop(0) # 修改
list.append(2)
l[0] = list   
list = d.setdefault('a',[])
list.append(1)
d['a'] = list

# 同时Manager的容器进行操作时是无需进行锁操作的
```  
- 详情见 [Manager-container](http://stackoverflow.com/questions/9436757/how-does-multiprocessing-manager-work-in-python)
- 详情见 [Manager-lock](http://stackoverflow.com/questions/8276933/python-multiprocessing-lock-issue)  


1.普通线程/进程的开启  

```
threading / multiprocessing
import threading

thread = threading.Thread(target=func, name=name)
thread.start()
thread.join()

from multiprocessing import Process

pro = Process(target=func, name=name, args=(v1, v2))
pro.start()
pro.join()
```  

2.线程池/进程池  

- multiprocessing / multiprocessing.dummy  

```
from multiprocessing.dummy import Pool as ThreadPool

pool = ThreadPool(thread_num)
pool.map(func, args_list)
pool.close()
pool.join()

from multiprocessing import Pool

pool = Pool()
pool.apply_async(func=func, args=(v1, v2))
pool.close()
pool.join()
```  

- tomorrow
  - 简单的异步修饰器  

```
from tomorrow import threads
@threads(n)
def func(agrs):
    pass
```
- concurrent.futures  
  - with 保证所有的进程/线程执行完毕后继续执行后面的语句
  - 可以使用submit、map但map只能只用传入list即函数的参数只能有一个

```
import concurrent.futures

# thread pool
with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
        for x in x_list:
            executor.submit(f, x)

# process pool
with concurrent.futures.ProcessPoolExecutor(max_workers=4) as executor:
        for num in fred:
            executor.submit(f, num)
```

### [Back](Python_Learning)