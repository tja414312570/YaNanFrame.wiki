# 路径映射
框架支持ant风格路径映射，具体参数参考[PathMatcher](https://github.com/tja414312570/YaNanFrame/wiki/antPath)
# 支持CRUD请求
* @RequstMapping:默认支持GET和POST的请求映射
* @GetMapping:仅支持Get方式的请求
* @PostMapping:仅支持Post方式的请求
* @DeleteMapping:仅支持Delete方式的请求
* @PutMapping:仅支持Put方式的请求
# @RequestMapping的特殊用法
* 当@RequestMapping修饰到类时，表示此类下所有的路径都在此映射之下，比如
```java
@RequestMapping("/parent")
public class api{
  @GetMapping("/api")
  public String api(){
    return "success";
  }
}
```
此时访问api接口的映射为{context}/parent/api