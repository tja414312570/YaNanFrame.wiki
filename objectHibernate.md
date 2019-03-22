# 对象编程
## 定义映射对象，其中一个Class文件对应数据库的表，字段对应数据库的列。支持无public的Get/Set的bean。bean实例化时不是用代理。bean要求无参构造器，映射之后会在数据库初始化时自动检查并创建对应数据表
## @Tab
* name 数据表明，不填写默认java的类名
* DB 数据库名称
* collate 排序规则
* charset 字符集

## @Column
* ignore 是否忽略此属性
* name 列名，默认此Field的名称
* type 列类型
* length 列的内容的长度
* size 数字等类型的长度
* Auto_Increment 是否将列定义为自增
* Primary_Key 是否将列定义为主键
* unique 是否将列添加到unique约束
* Annotations 列的注释
* collate 列的字符集
* charset 列的编码

##案例：编写一个简单的pojo
```java
@Tab(DB="YaNan_Account",name="dzct_account")
public class AdminModel implements Serializable{
	@Column(ignore=true)
	private static final long serialVersionUID = 1L;
	@UUID(groups=PostMapping.class)
	@Column(type="varchar",length=255,Annotations="账户唯一标示")
	private String aid;
	@Column(type="varchar",length=32,Annotations="手机号")
	private String mobile;
	@Column(type="varchar",length=56,Annotations="账号")
	private String account;
	private String username;
	@Column(type="varchar",length=255,Annotations="密码")
	private String password;
	@Date(groups=PostMapping.class)
	@Column(type="datetime",Annotations="创建日期")
	private String date;
	@Column(Annotations="账号状态")
	private int status;
	@Column(type="varchar",length=255,Annotations="备注")
	private String note;
}
```