# GET /friendships/requests

查询Follow请求.

## 路径
	http://api.fanfou.com/friendships/requests.[json|xml]

## 调用方法

	GET

## 限制条件

	需要用户登录

## 参数:

### page

- 作用: page用于指定返回结果的页码

- 格式: `page=page_id`

- 字段说明: 可选

### count

- 作用: 指定指定返回结果的条数

- 格式: `count=uid_count`

- 字段说明: 可选, count 取值范围1至60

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
 
		`json格式解释请见下方示例`

## 示例

``GET http://api.fanfou.com/friendships/requests.json``

	[
	    USER1,
	    USER2,
	    ...
	]
