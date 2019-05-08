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

# 您也可以在Bean 类进行配置，通过注解的形式
# 需要注意的是：
*  当@Authentication 修饰类时，表明此类下所有方法映射的请求都会被认证，此时可以通过@Chain放行某些接口
*  当@Authentication 修饰方法时，只对修饰的方法进行认证
*  认证注解
```java
	package com.YaNan.frame.servlets.session.annotation;

	import java.lang.annotation.ElementType;
	import java.lang.annotation.Repeatable;
	import java.lang.annotation.Retention;
	import java.lang.annotation.RetentionPolicy;
	import java.lang.annotation.Target;

	/**
	 * 接口认证标示。
	 * 20190105 支持转发，消息，重定向，上下文类型以及状态码
	 * @author yanan
	 *
	 */
	@Target({ElementType.METHOD,ElementType.TYPE})
	@Repeatable(AuthenticationGroups.class)
	@Retention(RetentionPolicy.RUNTIME)
	public @interface Authentication {

		/**
		 * 需要满足的角色，包含的角色才能进入
		 * 如果角色为or关系，使用数组方式
		 * 如果角色为and关系，使用，分开
		 * @return
		 */
		String[] roles() default {};
		/**
		 * 需要排除的角色,包含的角色不能进入
		 * @return
		 */
		String[] exroles() default {};
		/**
		 * 需要放行的接口，注解在类名时有效
		 * @return
		 */
		String[] chain() default {};
		/**
		 * 当角色认证失败时返回的内容
		 * @return
		 */
		String message() default "";
		/**
		 * 当认证失败时返回状态码 -1为默认
		 * @return
		 */
		int status() default -1;
		/**
		 * 当认证失败返回为内容时的上下文类型
		 * @return
		 */
		String contextType() default "text/html;charset=utf-8";
		/**
		 * 当角色认证失败时重定向到目标
		 * @return
		 */
		String redirect() default "";
		/**
		 * 当角色认证失败是转发目标
		 * @return
		 */
		String forward() default "";
	}
```
*  放行注解

```java
	package com.YaNan.frame.servlets.session.annotation;

	import java.lang.annotation.Retention;
	import java.lang.annotation.RetentionPolicy;

	/**
	 * 放行地址，通过此配置的地址不会经过验证
	 * @author yanan
	 *
	 */
	@Retention(RetentionPolicy.RUNTIME)
	public @interface Chain {
		/**
		 * 需要放行的地址的数组
		 * @return
		 */
		String[] chain();
	}
```