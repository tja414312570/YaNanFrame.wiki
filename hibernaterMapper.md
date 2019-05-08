#  框架提供mybatis的xml编写sql的能力
*  需要注意
*  *  wrapper标签中需要指定当前wrapper文件所属数据库（database);
*  支持的标签
*  *  sql
*  *  select 
*  *  update
*  *  insert
*  *  foreach
*  *  if
*  *  trim
*  *  include
#  支持sqlSession的调用
```java
	package com.YaNan.DZCT.Service.Desktop;

	import java.util.List;

	import com.YaNan.DZCT.Model.Dsktop.DesktopModel;
	import com.YaNan.DZCT.Model.User.AdminModel;
	import com.YaNan.frame.hibernate.database.Insert;
	import com.YaNan.frame.hibernate.database.SqlSession;
	import com.YaNan.frame.plugin.annotations.Register;
	import com.YaNan.frame.plugin.annotations.Service;
	import com.YaNan.frame.servlets.session.Token;

	@Register
	public class DesktopService {
		@Service
		private SqlSession sql;
		public int queryDesktopAllNum(String sid){
			return sql.selectOne("desktop.queryCount", sid);
		}
		public List<DesktopModel> queryDesktopAll(String sid) {
			return sql.selectList("desktop.queryList", sid);
		}
		public boolean createDesktop(DesktopModel desk) {
			AdminModel admin =  (AdminModel) Token.getToken().get(AdminModel.class);
			if(admin==null)
				throw new RuntimeException("user not login at token "+Token.getToken().getTokenId());
			desk.setSid(admin.getAid());
			Insert insert = new Insert(desk);
			return insert.insert();
		}
	}
```
#  支持映射到Interface
```java
	package com.YaNan.debug;

	import java.util.List;
	import java.util.Map;

	import com.YaNan.frame.plugin.annotations.Service;

	@com.YaNan.frame.hibernate.database.annotation.Sql
	@Service
	public interface test {
		public List<Map> test(String invalid, String string2);
		public List<Map> test(int i);
		public int insert(List<Object> list);
	}	
```
*  例子：
```xml
	<?xml version="1.0" encoding="UTF-8"?>
	<wrapper namespace="testSql" database="YaNan_Account">
		<select id="query" resultType="map">
			SELECT name FROM student
			<trim prefix = "where" prefixoverride="and or" suffix="" suffixoverride="and or">
				<if test="id != null and id > 0">id = #{id}</if>
				and
				<if test = 'name!=null'>name like '%'||#{name}||'%'</if>
			</trim>
			<if test="id == null">id = 0</if>
				
		</select>
		<select id="query1" resultType="map">
			SELECT * FROM student
		</select>
		<select id="query2" resultType="map">
			SELECT * FROM student
			<trim prefix = "where" prefixoverride="and or" suffix="" suffixoverride="and or">
				<if test="id != null and id > 0">id = #{id}</if>
				and
				<if test = 'name!=null'>name like '%'||#{name}||'%'</if>
			</trim>
			<if test="id == null">id = 0</if>
		</select>
		<select id="query5" resultType="map">
			SELECT * FROM student
			where name <![CDATA[<>]]> #{name}
			<trim prefix = "and" prefixoverride="and or" suffix="" suffixoverride="and or">
				<if test="id != null and id > 0">id = #{id}</if>
				and
				<if test = 'name!=null'>name like '%'||#{name}||'%'</if>
			</trim>
			<if test="id == null">id = 0</if>
		</select>
		<select id="queryCount" resultType="double">
			SELECT count(*) FROM student
			where name <![CDATA[<>]]> #{name}
			<trim prefix = "and" prefixoverride="and or" suffix="" suffixoverride="and or">
				<if test="id != null and id > 0">id = #{id}</if>
				and
				<if test = 'name!=null'>name like '%'||#{name}||'%'</if>
			</trim>
			<if test="id == null">id = 0</if>
		</select>
		<select id="queryTest" resultType = "map">
			select * from test where id = #{id}
		</select>
		<insert id="insert" resultType="int">
			insert into test ( id , name ) values 
			<foreach collection="list" index="index" item = "item" open="" separator="," close="">
				<if test = "item.id != null">
					( #{item.id} , #{item.name} )
				</if>
			</foreach>
			
		</insert>
		<update id="update" resultType="int">
			update test set name = ${name}
			<if test="id != null">
				 where id = #{id}
			</if>
		</update>
		<delete id="delete" resultType="int">
			delete from test where id = #{id}
		</delete>
		<sql id="tabname">
			${tabname}
		</sql>
		<sql id="foreach" resultType="map">
			SELECT * FROM 
			<include id="tabname" />
			<if test="list != null">
				where id in
				<foreach collection="list" index="index" item = "item" open="(" separator="," close=")">
					#{item}
				</foreach>
				or id = ${id}
			</if>
		</sql>
	</wrapper>
```
