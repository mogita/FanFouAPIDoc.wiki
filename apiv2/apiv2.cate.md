
# API Resources



## favorites

favorites 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="favorites.create.rest">POST /favourites/
</a></td>
<td>收藏指定消息
</td>
</tr>

<tr>
<td><a href="favorites.destroy.rest">DELETE /favourites/:statusid
</a></td>
<td>取消收藏指定消息(当前用户的收藏)
</td>
</tr>

<tr>
<td><a href="favorites.list.rest">GET /favourites/user_timeline/:userid/
</a></td>
<td>浏览指定用户收藏消息
</td>
</tr>

</table>


## friendships

friendships 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="friendships.create.rest">POST /friendships/
</a></td>
<td>添加用户为好友
</td>
</tr>

<tr>
<td><a href="friendships.destroy.rest">DELETE /friendships/:userid
</a></td>
<td>删除好友
</td>
</tr>

</table>


## account

account 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="account.update-profile.rest">PUT /account/profile
</a></td>
<td>通过更新用户个人资料
</td>
</tr>

</table>


## users

users 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="users.show.rest">GET /users/:userid
</a></td>
<td>显示指定的用户
</td>
</tr>

<tr>
<td><a href="users.friends.rest">GET /users/:userid/friends/
</a></td>
<td>返回用户的好友
</td>
</tr>

<tr>
<td><a href="users.followers.rest">GET /users/:userid/followers/
</a></td>
<td>返回用户的关注者
</td>
</tr>

<tr>
<td><a href="users.names.rest">GET /users/names/:nickname/
</a></td>
<td>搜索用户
</td>
</tr>

</table>


## statuses

statuses 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="statuses.show.rest">GET /statuses/:statusid
</a></td>
<td>显示指定的消息
</td>
</tr>

<tr>
<td><a href="statuses.mentions.rest">GET /statuses/mentions/
</a></td>
<td>显示提到当前用户的消息
</td>
</tr>

<tr>
<td><a href="statuses.public-timeline.rest">GET /statuses/public_timeline/
</a></td>
<td>显示随便看看的消息
</td>
</tr>

<tr>
<td><a href="statuses.replies.rest">GET /statuses/replies/
</a></td>
<td>显示回复当前用户的消息
</td>
</tr>

<tr>
<td><a href="statuses.delete.rest">DELETE /statuses/:statusid
</a></td>
<td>删除指定的消息
</td>
</tr>

<tr>
<td><a href="statuses.user-timeline.rest">GET /statuses/user_timeline/:userid/
</a></td>
<td>显示用户发出的消息
</td>
</tr>

<tr>
<td><a href="statuses.home-timeline.rest">GET /statuses/home_timeline/
</a></td>
<td>显示登录用户时间线
</td>
</tr>

<tr>
<td><a href="statuses.update.rest">POST /statuses/
</a></td>
<td>发送消息、图片
</td>
</tr>

</table>


##  错误代码和返回值

[[ErrorCodes_Responses]]
