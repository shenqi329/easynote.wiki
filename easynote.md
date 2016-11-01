##主要功能
设计一个自己的app，从后台服务器、策划、app开发都由自己完成。

##统一接口说明
通用接口采用Json格式，返回内容已code代表成功失败，desc代表信息，data代表具体的数据，后续不再描述
[响应通用格式] 
``` python
@requires_authorization
def somefunc(param1='', param2=0):
    '''A docstring'''
    if param1 > param2: # interesting
        print 'Greater'
    return (param2 - param1 + 1) or None
class SomeClass:
    pass
>>> message = '''interpreter
... prompt'''
```

##登录模块
###1.0注册
