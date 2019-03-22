# 数据响应

## 组件提供多种响应模式，除了默认提供的响应处理器外，支持扩展响应类型。

## 默认数据响应
* 无相应处理器时：将接口数据直接写入到响应流

* 转发响应处理器：将响应结果作为重定向的页面
  * @Forward 
  * suffix:前缀
  * prefix:后缀

* 重定向响应处理器：将响应结果作为重定向的页面
  * @Redirect 
  * suffix:前缀
  * prefix:后缀

* 文件响应处理器：将返回值为File接口作为文件流响应
  * @ResponseResource
  * enableBCT：是否启用断点续传
  * fileName：显示的下载的文件的名称，不填写时为文件的名称
  * buffer：缓存大小，默认2048
  * attachment：是否下载文件，为false时直接输出类容，默认开启

* 状态响应处理器：将响应结果直接作为响应的状态码
  * @ResponseStatus

* Json数据响应处理器：提供Json格式的数据响应
  * @ResponseJson
  * prefix：Json数据的前缀
  * suffix：Json数据的后缀


