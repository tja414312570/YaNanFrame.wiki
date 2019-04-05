## 热更新可以实现当class改变时级将新class加载到上下文
## 热更新组件需要使用Plugin代理
## 启用热更新：plugins中添加组件com.YaNan.test.dynamic.ClassHotUpdater
## 如何获取到更新的类容？
* 实现com.YaNan.frame.plugin.hot.ClassUpdateListener接口,
* 在配置文件中或使用注解声明为注册器
* 方法 updateClass：当检测到类更新时调用此方法
  * originClass : 原始类
  * updateClass : 目标类
  * updateOrigin : 目标类的原始类
  * updateFile ： 更新类的原始文件
## 当originClass为空时，表明updateClass为新添加类，当updateClass为空时，表明originClass为删除的类,都不为空时为替换类
## 案例  当类更新时修改Servlet映射
```java

	@Override
	public void updateClass(Class<?> originClass, Class<?> updateClass, Class<?> updateOrigin, File updateFile) {
		synchronized (this) {
			if(originClass!=null){
				if(updateClass!=null){//更新类
//					log.debug("try update servlet bean class : " + originClass.getName()+ " as new servlet bean class : " + updateClass.getName());
					addServletByScanBean(updateClass);
					rebuildServlet(originClass,updateClass);
				}else{//删除类时删除对应映射
//					log.debug("try remove servlet bean class : " + originClass.getName());
					rebuildServlet(originClass,null);
				}
			}else{//新添加类
//				log.debug("try add servlet bean class : " + updateClass.getName());
				addServletByScanBean(updateClass);
				rebuildServlet(null,updateClass);
			}
			
		}
		
	}
	/**
	 * 重构与类相关Servlet映射
	 * @param originClass
	 * @param updateClass
	 */
	public void rebuildServlet(Class<?> originClass, Class<?> updateClass) {
		Map<String, ServletBean> mapping = ServletMapping.getInstance().getServletMapping();
		Map<String, ServletBean> styleMapping = ServletMapping.getInstance().getServletMappingByStype(ActionStyle);
		Iterator<Entry<String, ServletBean>> iterator = mapping.entrySet().iterator();
		while (iterator.hasNext()) {
			Entry<String, ServletBean> entry = iterator.next();
			ServletBean bean = entry.getValue();
			if (bean.getServletClass().equals(originClass)) {
				log.debug("remove servlet mapping " + REQUEST_METHOD.getRequest(entry.getKey()) + ";info:"
						+ entry.getValue());
				styleMapping.remove(entry.getKey());
				iterator.remove();
			}else if(bean.getServletClass().equals(updateClass)){
				log.debug("add servlet mapping " + REQUEST_METHOD.getRequest(entry.getKey()) + ";info:"
						+ entry.getValue());
			}
		}
	}
	/**
	 * 添加servletBean通过扫描Bean
	 * @param updateClass
	 */
	public void addServletByScanBean(Class<?> updateClass) {
		Method[] methods = updateClass.getMethods();
		methodIterator: for (Method method : methods) {
			List<ServletDispatcher> sds = PlugsFactory.getPlugsInstanceList(ServletDispatcher.class);
			for (ServletDispatcher sd : sds) {
				Class<? extends Annotation>[] annosType = sd.getDispatcherAnnotation();
				for (Class<? extends Annotation> annoType : annosType) {
					if (annosType != null && method.getAnnotation(annoType) != null)
						if (sd.getBuilder().builder(annoType, method.getAnnotation(annoType), updateClass, method,
								ServletMapping.getInstance()))
							continue methodIterator;
				}
			}
		}
	}
```