# servlet部分

### 路径映射
* 路劲匹配:*单层路径，?不包含"/"字符的单个字符，**任意层字符。详细参考StringUtil.matchURI
* 所有路劲支持需要传递@RequestMapping及其扩展注解
* 路径变量：用{}包裹，支持变量，例如hello/{say} 匹配hello/*,
* 注解：
* @RequestMapping，请求映射，参数：value(string) = 请求路径；decode（boolean)=是否需要解析结果；CrossOrgin(boolean)=是否需要开启跨域请求；description（string）=描述，method(int[])=支持请求方式，默认post、get；attribute(string)=扩展使用。
* @GetMapping,Get方式的映射，参数：同@RequestMapping，没有method属性。
* @PostMapping,Post方式映射，参数：同@RequestMapping，没有method属性。
* @PutMapping，参数：同@RequestMapping，没有method属性。
* @DeleteMapping，参数：同@RequestMapping，没有method属性。

### 参数传递
* 默认支持参数：简单参数（string,boolean,int,long,double,float,date等及其包装类型和数组类型）。Token，HttpServletRequest，HttpServletResponse，PrintWriter，InputStream，OutputStream，HttpSession，Cookie[]，Local。简单pojo类型（含有简单参数和简单pojo的class)。
* 默认支持注解：（支持在映射方法的参数与pojo的Field）
* @CookieValue，获取CookieValue值，多个同名cookie取第一个。参数：value(string)=cookie名称；defaultValue(string)=当此参数不存在时的默认值
* @Date，当前日期值，参数：format(string)=日期格式化方式，默认 yyyy-MM-dd HH:mm:ss ；groups(Class<?>)=分组。
* @PathVariable，路径变量，value(string)=变量名称，defaultValue同CookieValue
* @RequestParam,请求参数，支持所有请求方式，当为post、delete、put请求时，body和url中有相同参数时，取url中参数，不同名时都可以取。参数：value(string)=参数名；defaultValue同CookieValue
* @RequestBody,请求体参数，当请求方式为post时有效，只获取请求体中参数。
* @RequestHeader,请求头参数，参数：同CookieValue。
* @SessionAttributes，session参数，参数：同CookieValue
* @UUID，获取一个UUID，参数：beginIndex(int)=截取uuid的开始位置，默认0；endIndex(int)=截取UUID的结束位置，默认-1；groups(Class<?>)=分组。
**Token扩展**
* @TokenAttribute，参数：value(string)=存储在Token中对象的Key
**文件上传**
* 直接使用File或FileItem参数类型接受，需要添加依赖commons-fileupload.jar；multiform的处理器为MultiFormParameterHandler