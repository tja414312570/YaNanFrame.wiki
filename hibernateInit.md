* 定义数据源文件
```xml
<Hibernate>
        <include></include>
	<include path="" />
	<!-- dataBase 数据库配置
		name 服务器应用默认数据库名称
		driver 驱动
		host,port
		username 数据库用户名
		password 数据库密码
		start 服务器启动时就初始化
                min 连接池最小数 默认2
                max 连接池最大数 默认4
      <wrapper>里为映射文件地址，多个用逗号分开
	 -->
	<wrapper>classpath:wrapper/**.xml</wrapper>
	<dataBase name="YaNan_SYSTEM">
		<driver>com.mysql.jdbc.Driver</driver>
		<host>localhost</host>
		<port>3306</port>
		<username>root</username>
		<password>tja950233140710W</password>
	</dataBase>
	<dataBase name="YaNan_Account">
		<driver>com.mysql.jdbc.Driver</driver>
		<host>localhost</host>
		<port>3306</port>
		<username>root</username>
		<password>tja950233140710W</password>
		<min>20</min>
		<max>120</max>
	</dataBase>
</Hibernate>
```
*  添加Plugin配置 
```json
plugins:[
		com.YaNan.frame.hibernate.database.HibernateContextInit,##组件类
		]
```