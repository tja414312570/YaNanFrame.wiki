YaNanFrame框架使用说明
项目结构及说明
**com.YaNan.frame.bean**
**--doBean **
**--Roles**
**--verCodeBean**
**--xmlBean**
**com.YaNan.frame.core    此包为web应用的核心之一，用于对应用的初始化提供基础支持**
**--AppContext   应用上下文初始化**
**--ApplicationContext**
**--initListener   实现tomcat容器中web应用的启动监听**
**--SystemException  提供web应用的异常监听**
**com.YaNan.frame.core.aspect   此包为应用的切面支持，切面的内容完全不影响原方法的执行，可以切的地方为所有Action类的方法和Model类的方法**
**--AspectBean   **
**--AspectContainer   切面容器，用于对初始化时切面接口的初始化和管理等**
**--JoinPoint    切面接口传入的切点信息**
**com.YaNan.frame.core.aspect.annotations  **
**--@Aspect     切面实现类的注解**
**com.YaNan.frame.core.aspcet.interfaces**
**--ASPECT_TYPE   切点类型**
**--AspectInterface   切点类需要实现的接口**
**com.YaNan.frame.core.init**
**--InitXML    用于初始化基础路径配置文件init.xml**
**com.YaNan.frame.core.reflect**
**--ClassLoader    类加载器，此类加载器为应用中用于控制类的类默认类加载器**
**--JavaCompilers    java编译器**
**--UrlClassLoader    URL类加载器**
**com.YaNan.frame.core.servlet**
**--DefaultDispatcher    默认Servlet调配器，提供action的基础赋值，值验证，执行方法和处理返回信息等**
**--defaultServletMapping    默认Servlet映射容器，用于提供服务器应用对Action处理类的映射的管理**
**--InitServlet    默认Servlet初始化处理类，用于提供Servlet容器的初始化，xml配置或ActionBean类进行映射**
**--ServletBean    Servlet处理类的映射对象**
**--ServletResult    Servlet处理之后的返回类型的映射对象**
**--URLSupport    提供URL的处理支持，如命名空间，路径，访问资源等**
**com.YaNan.frame.core.annotations**
**--@Action    Action注解，有效域为类的方法**
**--@ActionResults    Action结果注解,使用注解为@Result，此注解有效域为@Action的方法**
**--@NameSpces    命名空间注解，有效域类名，用于提供类中通用的命名空间**
**--@RESPONSE_METHOD   响应方法，支持OUTPUT输出，REDIRECT重定向，FORWARD转发**
**--@Validate   验证器注解，提供对类中Field的验证的支持**
**com.YaNan.frame.core.servletSupport**
**--DefaultFilter**
**--DefaultServlet   默认Servlet扩展，提供对HttpServletRequest  RequestContext，HttpServletResponse ResponseContext的获取支持**
**--ExpandUpload**
**--MultiFormServlet   表单上传支持，继承自DefaultServlet，提供对表单或文件等上传的支持**
**--@Upload   上传配置注解，提供当action类中有文件上传时的配置，仅在最低扩展为MultiFormServlet有效**
**--UploadConf**
**com.YaNan.frame.core.session **
**--ActionPool    Action管理池**
**--Role     角色接口**
**--TokenIterface  Token接口**
**--Token    Token实体类，提供Token的获取，查询，数据的查询，修改等**
**--TokenListener    Token角色验证接口处理接口**
**--TokenManager    Token的管理类，提供Token的初始化，容器的管理，配置文件的解析等**
**--TokenPool   Token容器，提供对所有Token的管理**
**com.YaNan.frame.core.session.annotation**
**--@Chain   放行处理配置注解**
**--@iToken    Token的配置注解，主要用于角色验证，仅在Action方法有效**
**--@NoToken**
**--@TokenObject   Token对象，当Token中存有含有此注解的类时，扩展类或为此类的Field进行赋值**
**com.YaNan.frame.core.session.defaultConfigure   默认Token的配置**
**--DefaultHiberanateImpl    默认Token数据持久层接口**
**--TokenCellEntity    默认TokenCell实体类，用于提供对Token的基础属性**
**--TokenDataEntity    默认的Token的持久化的数据实体映射**
**com.YaNan.frame.core.session.entity**
**--Failed   Token验证失败时的映射**
**--Result   Token验证的自定义返回的处理**
**--TokenBean**
**--TokenConfigure  token的配置的映射**
**--TokenEntity    token处理配置的实体映射**
**com.YaNan.frame.core.session.exception**
**--TokenIdIsNulllException**
**com.YaNan.frame.core.session.filter**
**--TokenFilter    token过滤器类**
**com.YaNan.frame.core.session.hibernate**
**--TokenCell**
**com.YaNan.frame.core.session.interfaceSupport**
**--Token_Command_Type   Token命令类型**
**--TokenFilterInterface    Token过滤器接口**
**--TokenHibernateInterface   Token数据持久化接口**
**comYaNan.frame.core.session.servletSupport**
**--TokenServlet    扩展的Action扩展类，提供对Token的获取，以及对@TokenObject的支持**

