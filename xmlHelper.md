```java
/**
 * xml解析工具，反向加载，通过java映射寻址xml，主要通过注解方式驱动，所有对象通过PlugsHandler代理</br>
 * Encode注解，用于提供读取xml的字符集 Attribute 可用于Field，标示该字段是一个节点的属性，用于基础类型 tip:基础类型</br>
 * java八中基础类型与String类型以及对应的数组类型 Element 用于集合或其他pojo类型，如List，Map，或自定义类型，可以用于类声明</br>
 * Value 用于Field，标示该字段是节点的文本值 AsXml 用于Field,标示该字段为该节点作为xml Ignore 不处理该标签 Type</br>
 * 用于指定聚合类的实现类 20180919</br>
 * 支持Encode注解，Attribute注解，Element注解，Value注解，AsXml注解，Ignore注解,Type注解</br>
 * 支持List，简单POJO以及基本数据类型</br>
 * 20181010 新增MappingGroup的支持，重构代码结构</br>
 * 20181011 FieldTypes{@link com.YaNan.frame.util.beans.xml.FieldType}新增All类型，支持类所有Field的获取</br>
 * 
 * @author yanan
 *
 */
```