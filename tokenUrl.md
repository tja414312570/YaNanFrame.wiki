# 当需要对Web URL进行安全管理时，使用以下配合
```xml
	<token namespace="/**" roles="admin,root"
	  chain="register,about,/,feedback,/docs/**,/app/**,/account*,/lib/**,
	  /account/mobile*,/account/mobile/sms*,/favicon.ico,
	  /token/account,/token/mobile,/login*
	  /layuicms**,/css/**,/js/**,/img/**,/html/pages-500.html,/html/pages-404.html">
		<failed command="redirect">/login</failed>
	</token>
```
# 属性：
*  namespace:命名空间
*  roles：放行的角色
*  chain：放行的地址（当角色不满足时放行的路劲）
*  failed：当验证失败跳转的地址