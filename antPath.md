#  PathMatcher提供框架ant风格的路径匹配功能
##  url匹配规则：
* *匹配多个不包含/的字符
* **匹配任意字符
* ?匹配任意单个非/字符
## 变量支持：
* 变量用{}包裹，分为两个部分，括号前部分填名称，后部分填规则。
* 例如/path{var*},/path{var**},/path{var??}
* 当匹配为?的变量时，支持?后加数字来匹配固定数量的?，例如{var???}与{var?3}相等，{var???????}与{var?6}相等。
使用案例
```java
package a.test.hibernate;

import com.YaNan.frame.util.PathMatcher.Matcher;
import com.YaNan.frame.util.PathMatcher.Token;

public class Main {
	public static void main(String[] args) {
		Matcher matcher = com.YaNan.frame.util.PathMatcher.match("/ab{1*}c{2??}c{3*}/{4**}/{5?5}/{6**}/ds/**rd**", 
				"/abxdfercdfcx/llll/sejlf/asdkfelrj/skdfds/s/h/asleje/dsdfds/ds/dsee/lsete/rd/ds/rd/rter")		;
		System.out.println("匹配结果："+matcher.isMatch());
		for(Token token : matcher.getTokens())
			if(token.getName()!=null)
				System.out.println("变量名："+token.getName()+" 变量值:"+token.getValue());
	}
}


```
输出结果
```java
匹配结果：true
变量名：1 变量值:xdfer
变量名：2 变量值:df
变量名：3 变量值:x
变量名：4 变量值:llll
变量名：5 变量值:sejlf
变量名：6 变量值:asdkfelrj/skdfds/s/h/asleje/dsdfds
```