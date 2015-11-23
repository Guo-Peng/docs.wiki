### 编码

1.requests(源码阅读)
- 使用requests进行网页获取时会自动识别网页的charset格式并按照该格式进行解码，
如果获取不到页面信息就使用默认的解码格式(ISO-8859-1)

- 有些页面为了防爬会故意将页面设置为requests不能获取到格式的形式，然后获取的
内容由于格式不对应往往会只得到乱码，解决方法:
  - 是手动设置解码格式
  - 得到内容后使用ISO-8859-1进行编码然后得到网页的正确编码，然后使用正确地格式进行解码就会得到正确的unicode内容  

'''  
res.encoding = 'utf-8'  
 # 或者  
content.text.encode('ISO-8859-1').decode('utf-8')  
 # 或者  
 # 直接得到正确地unicode  
content.encode('raw_unicode_escape')  
''' 

- 参考页面[链接](http://cn.v2ex.com/t/172276)  

2.



### [Back](Python_Learning)