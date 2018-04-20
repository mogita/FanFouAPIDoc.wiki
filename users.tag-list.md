# GET /users/tag_list

获取用户标签列表

## 路径

	http://api.fanfou.com/users/tag_list.[json|xml]

## 调用方法

	GET

## 限制条件

    用户登录或者指定用户id

## 参数:

### id

- 作用: 目标用户的id，未设置则为当前登录用户

- 格式: `id=user_id`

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

``GET http://api.fanfou.com/users/tag_list.json``

	{
		"tag1",
		"tag2",
		...
	}
