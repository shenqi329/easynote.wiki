##主要功能
设计一个自己的app，从后台服务器、策划、app开发都由自己完成。

##统一接口说明
通用接口采用Json格式，返回内容已code代表成功失败，desc代表信息，data代表具体的数据，后续不再描述
###[响应通用格式] 
``` json
{
    "code":"000001",
    "resp":"success",
    "data":{
    }
}
```
###表格code编码
| value      |    desc  | info  |
| :--------  | :--------| :--------  |
| 000001     | success  |  success   |
| 000002     | resource is exist     |  resource is exist |

##登录模块
###1.0用户
####用户注册
HTTP请求
```
POST /user/register
```
请求参数
| 参数      |    必选  | 字段类型  | 字段说明 |
| :--------  | :--------| :--------| :-------- |
|name        |yes       |string    |用户名      |
|password    |yes       |string    |密码      |

返回字段说明
| 参数      |   字段类型  | 字段说明 |
| :--------  | :--------| :--------| 

返回JSON示例
``` json
{
	"code":"000001",
	"desc":"success",
	"data":{
		"name":"testname"
	}
}
```

####用户存在
HTTP请求
```
GET /user/{username}
```
请求参数
| 参数      |    必选  | 字段类型  | 字段说明 |
| :--------  | :--------| :--------| :-------- |

返回字段说明
| 参数      |   字段类型  | 字段说明 |
| :--------  | :--------| :--------|
|exist|bool|是否存在|

返回JSON示例
``` json
{
	"code":"000001",
	"desc":"success",
	"data":{
		"exist":true
	}
}
```
