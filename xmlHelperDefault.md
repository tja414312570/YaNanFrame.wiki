##  类注解
* @Encode 解析xml的字符编码
* @Path 用于提供xml寻址路径
* @Resource 用于提供xml文件
* @XmlFile 

##   域注解 部分同一属性 value==》默认值，name==》属性名或标签名，不填写name时为被修饰的fieldName
* @AsXml 将当前节点作为xml原型
* @Attribute 获取节点的属性 
* @Element 节点元素，用于List等聚合Field，或非基本类型的pojo类型，作用于更节点的java映射的类声明处时，name为根路径，作用于Field时为节点名称
* @FieldType 扫描类Field时的方式，支持DECLARED,ALL,DEFAULTED等三种方式分别对应扫描反射对应getDeclaredField,getFiled,以及ClassHelper中的getAllFields。
* @Ignore 此注解的Field会被忽略
* @NodeName 获取当前节点的节点名称
* @NodePath 获取当前节点的节点路径
* @NodeUniquePath 获取当前节点的节点路径
* @Path 
* @Type 声明pojo类的实现类
*@Value 获取Element的非标签元素的文本值

##  集合类注解
* @Mapping 当Field类型为List、Map及其实现类时有效，用于一个集合对应多种实体。是MappingGroup的数组的实现类
* @Key 当类型为Map时的Key值取值