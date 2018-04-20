饭否API文档
====

最新更改
-----
* 2012-04-09 添加django-fanfouapi和示例代码
* 2012-03-29 新API版本的设计草稿[[API2]].
* 2011-11-22 用户搜索[[search.users]]可以工作.
* 2011-11-22 新增了两个私信API, 对话列表[[direct-messages.conversation-list]] 和对话　[[direct-messages.conversation]]
* 2011-11-22 新增了接口访问频次的限制的文档说明。
* 2011-11-21 新增了用户授权地址 http://m.fanfou.com/oauth/authorize, 手机浏览器用户可以被重定向到这个地址授权。

接口访问频次限制
-----

饭否API限制用户每个小时能调用API的最大次数

* 对于登录用户，使用每小时访问次数来限制, 目前此值定为1500次/小时
* 对于未登录用户，使用每小时单IP访问次数限制，目前此值定为1500次/小时

以上访问限制可能在未来有所变化，本文档将随时更新。登录用户可以通过API [[account.rate-limit-status]] 随时查看剩余可访问频次限制。

认证
-----
饭否API目前支持的认证方式如下

* [[OAuth]]  采用OAuth 1.0版本
* [[XAuth]] 为移动设备简化的OAuth认证
* Basic Auth，由于basic auth的不安全性，将在近期内被替换，请考虑使用OAuth, XAuth等。

API文档
-----
饭否API调用的详细文档见
[[API Endpoints]]