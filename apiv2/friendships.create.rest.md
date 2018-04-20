# POST /friendships/

添加用户为好友

## 路径

	http://rest.fanfou.com/friendships/

## 调用方法
	
	POST

## 参数： 

        |作用       |格式       |字段说明
--------|-----------|-----------|------------
userid     |指定用户id| |必选

## 返回值：

返回用户信息

- 使用方法

```bash
curl -X POST "rest.fanfou.com/friendships/?oauth_token=$oauth_token" -d"userid=porco" | python -mjson.tool
```

- 返回值

```javascript
{
    "created_at": "Sun Jun 10 02:45:39 +0000 2007", 
    "description": "", 
    "favourites_count": 0, 
    "followed": true, 
    "followers_count": 16, 
    "following": true, 
    "friends_count": 0, 
    "id": 170041, 
    "location": "", 
    "profile_image_url": "http://photo.lcff.com/s0/00/00/00.jpg", 
    "profile_image_url_large": "http://photo.lcff.com/l0/00/00/00.jpg", 
    "protected": false, 
    "screen_name": "porco", 
    "statuses_count": 2322, 
    "url": "porco", 
    "website": ""
}
```