#当程序调用BeanFactory时，程序就会自动初始化
```java
package com.YaNan.test.plugin;

import com.YaNan.frame.plugin.PlugsFactory;

import redis.clients.jedis.Jedis;

public class PluginInit {
	public static void main(String[] args) {
		PlugsFactory.init("classpath:*.conf");
		Jedis jedis = PlugsFactory.getBean("jedis");
		jedis.set("key1", "value1");
		System.out.println(jedis.get("key1"));
	}
}

```
#在Web项目中，想要在服务启动时跟随启动，需要在Web.xml中配置监听

```xml
 <!-- 
  	如果不使用参数，默认加载classpath下所有的.conf文件
   -->
  <context-param> 
        <param-name>contextConfigure</param-name> 
        <param-value> 
            /WEB-INF/classes/plugin.conf
        </param-value> 
   </context-param> 
   <!-- 
   	设置监听器
    -->
   <listener>
        <listener-class>com.YaNan.frame.plugin.PluginAppincationContext</listener-class>
    </listener>
```
或则，你也可以通过自己的监听器启动
```java
package com.YaNan.test.plugin;

import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;
import javax.servlet.annotation.WebListener;

import com.YaNan.frame.plugin.PluginAppincationContext;

@WebListener
public class ServerListener implements ServletContextListener {
	PluginAppincationContext app;
	@Override
	public void contextDestroyed(ServletContextEvent ctx) {
		ctx.getServletContext().setInitParameter("contextConfigure", "classpath:/plugin.conf");
		app = new PluginAppincationContext();
		app.contextInitialized(ctx);
	}

	@Override
	public void contextInitialized(ServletContextEvent ctx) {
		if(app!=null)
			app.contextDestroyed(ctx);
	}

}

```