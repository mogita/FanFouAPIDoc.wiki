# GET /statuses/followers

返回用户的前100个关注者

## 路径

    http://api.fanfou.com/statuses/followers.[json|xml|rss]

## 调用方法

    GET

## 限制条件

    用户登录, 目标用户为当前用户关注者或未设置隐私

## 参数:

### id

- 作用: 目标用户的id，未设置则为当前登录用户

- 格式: `id=user_id`

- 字段说明: 可选

### count

- 作用：指定一次请求返回的用户数量，默认值为100

- 格式： `count=20`

- 字段说明：可选

### page

- 作用: 此api每次返回100个关注者, page用于指定返回结果的页码

- 格式: `page=page_id`

- 字段说明: 可选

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

        返回一个由用户的详细信息组成的数组，用户的详细信息格式参见[[users.show]]

            {
                user_0,
                user_1,
                ...
            }
