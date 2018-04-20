# POST /2/users/cancel_recommendation [Ver 2.0]

忽略系统推荐的好友

## 路径

	http://api.fanfou.com/2/users/cancel_recommendation.[json|xml]

## 调用方法

	POST

## 限制条件

	用户登录

## 参数:

### id

- 作用: 指定忽略系统推荐好友的user_id，或者loginname

- 格式: `id=user_id|loginname`

- 字段说明: 必选

### mode

- 作用: 当`mode=default`(默认)时,返回消息中用户信息包含用户自定义profile.`mode=lite`, profile不会包含在返回信息中

- 格式: `mode=[default|lite]`

- 字段说明: 可选

### format

- 作用: 当format=html时,返回消息中@提到的用户,网址等输出html链接

- 格式: format=html

- 字段说明: 可选

### callback

- 作用: 当使用json格式时,生成的json对象将作为参数传给指定的javascript函数

- 格式: callback=javascript函数名

- 字段说明: 可选

## 返回结果

### 成功

- HTTP Status Code

    `200 OK HTTP/1.1`
 
- 返回值
 
	* json格式

        好友的详细信息，格式参见[[users.show]]

### 失败

- HTTP Status Code

    `404 Not Found HTTP/1.1`
