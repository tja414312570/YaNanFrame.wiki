# 框架提供无状态Token的获取，获取方式如下。作为WEB映射时也可以通过参数注入
```java
Token token = Token.getToken();
void xMethod(Token token);
```