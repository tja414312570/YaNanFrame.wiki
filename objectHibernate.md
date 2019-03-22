# 对象编程
## 定义映射对象 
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