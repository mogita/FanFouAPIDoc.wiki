# POST /account/update_profile

通过 API 更新用户资料

## 路径

	http://api.fanfou.com/account/update_profile.[json|xml]

## 调用方法
	
	POST


## 条件限制

	需要登陆

## 参数： 

### url

- 作用：指定自定义网址
- 格式：URL
- 字段说明：可选

### mode

- 作用: 当`mode=default`(默认)时,返回消息中用户信息包含用户自定义profile.`mode=lite`, profile不会包含在返回信息中

- 格式: `mode=[default|lite]`

- 字段说明: 可选

### callback

- 作用: 当使用json格式时,生成的json对象将作为参数传给指定的javascript函数

- 格式: callback=javascript函数名

- 字段说明: 可选

### location

- 作用：指定所在地位置
- 格式：字符串
- 字段说明：可选

### description 

- 作用：指定自述
- 格式：字符串
- 字段说明：可选

### name

- 作用：指定姓名
- 格式：字符串
- 字段说明： 可选

### email 

- 作用：指定电子邮件
- 格式：字符串
- 字段说明： 可选

## 返回值：

### 成功

返回用户信息

- HTTP Status Code
    `200 OK HTTP/1.1`

- 返回值

        * json格式
       
        返回 user json 格式参见 [[users.show]]
            

### 失败

- HTTP Status Code
    `401 Unauthorized HTTP/1.1`
