# POST /blocks/create

把指定id用户加入黑名单

## 路径

	http://api.fanfou.com/blocks/create.[json|xml|rss]

## 调用方法

	POST

## 限制条件

	用户登录

## 参数:

### id

- 作用: 指定目标用户的user_id或者loginname

- 举例: `id=testUser`

- 字段说明: 必需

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

        被拉黑用户详细信息，格式参见[[users.show]]
