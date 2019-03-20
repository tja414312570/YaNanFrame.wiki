##  PathMatcher提供框架ant风格的路径匹配功能
*  url匹配规则，*匹配多个不包含/的字符，**匹配任意字符,?匹配任意单个非/字符
*  变量规则，变量用{}包裹，分为两个部分，括号前部分填名称，后部分填规则，例如/path{var*},/path{var**},/path{var??}，当匹配为?的变量时，支持?后加数字来匹配固定数量的?，例如{var???}与{var?3}相等，{var???????}与{var?6}相等。
使用案例
```java
package a.test.hibernate;

import com.YaNan.frame.util.PathMatcher.Matcher;
import com.YaNan.frame.util.PathMatcher.Token;

public class Main {
	public static void main(String[] args) {
		Matcher matcher = com.YaNan.frame.util.PathMatcher.match("/ab{1*}c{2??}c{3*}/{4**}/{5?5}/{6**}/ds/**rd**", 
				"/abxdfercdfcx/llll/sejlf/asdkfelrj/skdfds/s/h/asleje/dsdfds/ds/dsee/lsete/rd/ds/rd/rter")		;
		System.out.println(matcher.isMatch());
		for(Token token : matcher.getTokens())
			System.out.println(token);
	}
}

```
输出结果
```java
true
Token [index=0, token=/ab, name=null, value=null, type=0]
Token [index=1, token=*, name=1, value=xdfer, type=1]
Token [index=2, token=c, name=null, value=null, type=0]
Token [index=3, token=??, name=2, value=df, type=3]
Token [index=4, token=c, name=null, value=null, type=0]
Token [index=5, token=*, name=3, value=x, type=1]
Token [index=6, token=/, name=null, value=null, type=0]
Token [index=7, token=**, name=4, value=llll, type=2]
Token [index=8, token=/, name=null, value=null, type=0]
Token [index=9, token=?????, name=5, value=sejlf, type=3]
Token [index=10, token=/, name=null, value=null, type=0]
Token [index=11, token=**, name=6, value=asdkfelrj/skdfds/s/h/asleje/dsdfds, type=2]
Token [index=12, token=/ds/, name=null, value=null, type=0]
Token [index=13, token=**, name=null, value=dsee/lsete/, type=2]
Token [index=14, token=rd, name=null, value=null, type=0]
Token [index=15, token=**, name=null, value=/ds/rd/rter, type=2]
```