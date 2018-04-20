# API Resources



## search

search 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="search.public-timeline">GET /search/public_timeline
</a></td>
<td>搜索全站消息(未设置隐私用户的消息)
</td>
</tr>

<tr>
<td><a href="search.users">GET /search/users
</a></td>
<td>搜索全站用户(只返回其中未被ban掉的用户)
</td>
</tr>

<tr>
<td><a href="search.user-timeline">GET /search/user_timeline
</a></td>
<td>搜索指定用户消息
</td>
</tr>

</table>


## blocks

blocks 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="blocks.ids">GET /blocks/ids
</a></td>
<td>获取用户黑名单id列表
</td>
</tr>

<tr>
<td><a href="blocks.blocking">GET /blocks/blocking
</a></td>
<td>获取黑名单上用户资料
</td>
</tr>

<tr>
<td><a href="blocks.create">POST /blocks/create
</a></td>
<td>把指定id用户加入黑名单
</td>
</tr>

<tr>
<td><a href="blocks.exists">GET /blocks/exists
</a></td>
<td>检查用户是否被加入了黑名单
</td>
</tr>

<tr>
<td><a href="blocks.destroy">POST /blocks/destroy
</a></td>
<td>将指定id用户解除黑名单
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
<td><a href="users.tagged">GET /users/tagged
</a></td>
<td>返回标记为指定标签的用户列表
</td>
</tr>

<tr>
<td><a href="users.show">GET /users/show
</a></td>
<td>返回好友或未设置隐私用户的信息
</td>
</tr>

<tr>
<td><a href="users.tag-list">GET /users/tag_list
</a></td>
<td>获取用户标签列表
</td>
</tr>

<tr>
<td><a href="users.followers">GET /users/followers
</a></td>
<td>返回用户的最近登录的关注者
</td>
</tr>

<tr>
<td><a href="users.recommendation">GET /users/recommendation
</a></td>
<td>返回系统推荐的好友
</td>
</tr>

<tr>
<td><a href="users.cancel-recommendation">POST /users/cancel_recommendation
</a></td>
<td>忽略系统推荐的好友
</td>
</tr>

<tr>
<td><a href="users.friends">GET /users/friends
</a></td>
<td>返回最近登录的用户好友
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
<td><a href="account.verify-credentials">GET/POST /account/verify_credentials
</a></td>
<td>检查用户名密码是否正确
</td>
</tr>

<tr>
<td><a href="account.update-profile-image">POST /account/update_profile_image
</a></td>
<td>通过 API 更新用户头像
</td>
</tr>

<tr>
<td><a href="account.rate-limit-status">GET /account/rate_limit_status
</a></td>
<td>获取 API 限制
</td>
</tr>

<tr>
<td><a href="account.update-profile">POST /account/update_profile
</a></td>
<td>通过 API 更新用户资料
</td>
</tr>

<tr>
<td><a href="account.notification">GET /account/notification
</a></td>
<td>返回未读的mentions, direct message 以及关注请求数量
</td>
</tr>

<tr>
<td><a href="account.update-notify-num">POST /account/update_notify_num
</a></td>
<td>向饭否更新当前app上的新提醒数量
</td>
</tr>

<tr>
<td><a href="account.notify-num">GET /account/notify_num
</a></td>
<td>获取当前app上的新提醒数量
</td>
</tr>

</table>


## saved-searches

saved-searches 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="saved-searches.create">POST /saved_searches/create
</a></td>
<td>收藏搜索关键字
</td>
</tr>

<tr>
<td><a href="saved-searches.destroy">POST /saved_searches/destroy
</a></td>
<td>删除收藏的搜索关键字
</td>
</tr>

<tr>
<td><a href="saved-searches.show">GET /saved_searches/show
</a></td>
<td>返回搜索关键字的详细信息
</td>
</tr>

<tr>
<td><a href="saved-searches.list">GET /saved_searches/list
</a></td>
<td>列出登录用户保存的搜索关键字
</td>
</tr>

</table>


## photos

photos 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="photos.user-timeline">GET /photos/user_timeline
</a></td>
<td>浏览指定用户的图片
</td>
</tr>

<tr>
<td><a href="photos.upload">POST /photos/upload
</a></td>
<td>上传图片
</td>
</tr>

</table>


## trends

trends 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="trends.list">GET /trends/list
</a></td>
<td>列出饭否热门话题
</td>
</tr>

</table>


## followers

followers 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="followers.ids">GET /followers/ids
</a></td>
<td>返回用户关注者的id列表
</td>
</tr>

</table>


## favorites

favorites 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="favorites.destroy">POST /favorites/destroy
</a></td>
<td>取消收藏指定消息(当前用户的收藏)
</td>
</tr>

<tr>
<td><a href="favorites">GET /favorites
</a></td>
<td>浏览指定用户收藏消息(未设置隐私用户或登录用户好友)
</td>
</tr>

<tr>
<td><a href="favorites.create">POST /favorites/create
</a></td>
<td>收藏消息(当前用户关注者和未设置隐私用户发出的消息)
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
<td><a href="friendships.create">POST /friendships/create
</a></td>
<td>添加用户为好友
</td>
</tr>

<tr>
<td><a href="friendships.destroy">POST /friendships/destroy
</a></td>
<td>取消关注好友
</td>
</tr>

<tr>
<td><a href="friendships.requests">GET /friendships/requests
</a></td>
<td>查询Follow请求.
</td>
</tr>

<tr>
<td><a href="friendships.deny">POST /friendships/deny
</a></td>
<td>拒绝好友请求
</td>
</tr>

<tr>
<td><a href="friendships.exists">GET /friendships/exists
</a></td>
<td>查询两个用户之间是否有follow关系 如果user_a关注user_b则返回 true, 否则返回false.
</td>
</tr>

<tr>
<td><a href="friendships.accept">POST /friendships/accept
</a></td>
<td>接受好友请求
</td>
</tr>

<tr>
<td><a href="friendships.show">GET /friendships/show
</a></td>
<td>返回两个用户之间follow关系的详细信息
</td>
</tr>

</table>


## friends

friends 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="friends.ids">GET /friends/ids
</a></td>
<td>返回用户好友的id列表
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
<td><a href="statuses.destroy">POST /statuses/destroy
</a></td>
<td>删除指定的消息
</td>
</tr>

<tr>
<td><a href="statuses.friends-timeline">GET /statuses/friends_timeline
</a></td>
<td>显示指定用户好友的20条消息(未设置隐私用户和登录用户好友的消息)
</td>
</tr>

<tr>
<td><a href="statuses.home-timeline">GET /statuses/home_timeline
</a></td>
<td>显示指定用户及其好友的消息(未设置隐私用户和登录用户好友的消息)
</td>
</tr>

<tr>
<td><a href="statuses.public-timeline">GET /statuses/public_timeline
</a></td>
<td>显示20条随便看看的消息(未设置隐私用户的消息)
</td>
</tr>

<tr>
<td><a href="statuses.replies">GET /statuses/replies
</a></td>
<td>显示回复当前用户的20条消息(未设置隐私用户和登录用户好友的消息)
</td>
</tr>

<tr>
<td><a href="statuses.followers">GET /statuses/followers
</a></td>
<td>返回用户的前100个关注者
</td>
</tr>

<tr>
<td><a href="statuses.update">POST /statuses/update
</a></td>
<td>发送消息
</td>
</tr>

<tr>
<td><a href="statuses.user-timeline">GET /statuses/user_timeline
</a></td>
<td>浏览指定用户已发送消息
</td>
</tr>

<tr>
<td><a href="statuses.friends">GET /statuses/friends
</a></td>
<td>返回用户好友
</td>
</tr>

<tr>
<td><a href="statuses.context-timeline">GET /statuses/context_timeline
</a></td>
<td>按照时间先后顺序显示消息上下文(好友和未设置隐私用户的消息)
</td>
</tr>

<tr>
<td><a href="statuses.mentions">GET /statuses/mentions
</a></td>
<td>显示回复/提到当前用户的20条消息(未设置隐私用户和登录用户好友的消息)
</td>
</tr>

<tr>
<td><a href="statuses.show">GET /statuses/show
</a></td>
<td>返回好友或未设置隐私用户的某条消息
</td>
</tr>

</table>


## direct-messages

direct-messages 相关API

<table>
<tr>
<td>路径</td>
<td>描述</td>
</tr>

<tr>
<td><a href="direct-messages.destroy">POST /direct_messages/destroy
</a></td>
<td>删除某条私信
</td>
</tr>

<tr>
<td><a href="direct-messages.conversation">GET /direct_messages/conversation
</a></td>
<td>以对话的形式返回当前用户与某用户的私信
</td>
</tr>

<tr>
<td><a href="direct-messages.new">POST /direct_messages/new
</a></td>
<td>发送私信
</td>
</tr>

<tr>
<td><a href="direct-messages.conversation-list">GET /direct_messages/conversation_list
</a></td>
<td>以对话的形式返回当前用户的私信列表
</td>
</tr>

<tr>
<td><a href="direct-messages.inbox">GET /direct_messages/inbox
</a></td>
<td>显示20条收件箱中的私信
</td>
</tr>

<tr>
<td><a href="direct-messages.sent">GET /direct_messages/sent
</a></td>
<td>显示发件箱中的私信
</td>
</tr>

</table>


##  错误代码和返回值

[[ErrorCodes_Responses]]