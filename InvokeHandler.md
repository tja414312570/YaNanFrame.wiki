# 方法拦截是当程序调用实例的一个方法时，Plugin会搜索到此方法的方法拦截器，此拦截器需要实现com.YaNan.frame.plugin.handler.InvokeHandler，通过此拦截器，你可以获取到实例一下内容：
* MethodHandler methodHandler:用于方法调用的相关信息
* 你可以得到如下信息：
  * plugsProxy:组件代理
  * method:调用方法
  * invokeHandlerSet:此方法的拦截器链
  * methodProxy:方法的代理
  * parameters:传入的参数
  * originResult:原始结果
  * headerResult:前置拦截结果
  * interruptResult:中断结果
* 同时，你可以设置相关属性通过set/get(Attribute)
# 方法拦截器通过methodHandler.interrupt(Object result)中断原方法的执行，并返回一个结果。
# 方法拦截可以捕获到方法的异常
# 方法
```java
    /**
	 * 在方法调用之前
	 * @param methodHandler
	 */
	void before(MethodHandler methodHandler);
	/**
	 * 在方法调用之后执行
	 * @param methodHandler
	 */
	void after(MethodHandler methodHandler);
	/**
	 * 在调用方法异常时执行
	 * @param methodHandler
	 * @param e
	 */
	void error(MethodHandler methodHandler, Throwable e);
```
# @Register配置：
```java
@Support(Service.class)//仅作用于具有@Service修饰的Parameter、Field时的构造器
@Register(attribute="*",description="Service服务的注入")//attribute，匹配的包路径，此处为所有类，description为服务描述
```
# 案例，通过构造器拦截实现将具有@Service参数的构造器注入一个服务实体
```java
/**
 * 组件注入
 * @author yanan
 *
 */
@Support(Service.class)
@Register(attribute="*",description="Service服务的注入")
public class PluginWiredHandler implements InvokeHandler{

	@Override
	public void before(MethodHandler methodHandler) {
		Service service;
		Parameter[] parameters = methodHandler.getMethod().getParameters();
		Object[] arguments = methodHandler.getParameters();
		for(int i = 0;i<parameters.length;i++){
			Parameter parameter = parameters[i];
			service = parameter.getAnnotation(Service.class);
			if(service!=null){
				if(arguments[i]==null){
					Class<?> type = parameters[i].getType();
					if(!service.id().trim().equals("")){
						arguments[i] = BeanContainer.getContext().getBean(service.id());
						if(arguments[i]==null)
							throw new PluginRuntimeException("could not found bean id for \""+service.id()+"\" at parameter \""+parameter.getName()+"\" at method \""+methodHandler.getMethod().getName() +"\" at "+methodHandler.getPlugsProxy().getRegisterDescription().getRegisterClass());
					}else if(type.isArray()){
						List<?> obj = PlugsFactory.getPlugsInstanceListByAttribute(type, service.attribute());
						arguments[i] = obj;
					}else if(type.getClass().equals(List.class)){
						List<?> obj = PlugsFactory.getPlugsInstanceListByAttribute(type, service.attribute());
						arguments[i] = obj;
					}else{
						Object obj = null;
						try{
							obj=  PlugsFactory.getPlugsInstanceByAttributeStrict(type,service.attribute());
						}catch(Throwable t){
							obj = BeanContainer.getContext().getBean(type);
						}
						if(obj==null)
							throw new PluginRuntimeException("could not found register or bean at parameter \""+parameter.getName()+"\" at method \""+methodHandler.getMethod().getName() +"\" at "+methodHandler.getPlugsProxy().getRegisterDescription().getRegisterClass());
						arguments[i] = obj;
					}
					
				}
			}
		}
	}

	@Override
	public void after(MethodHandler methodHandler) {
	}

	@Override
	public void error(MethodHandler methodHandler, Throwable e) {
	}
}
```