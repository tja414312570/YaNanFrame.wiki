# 参数验证
## 标准验证JSR303
基础验证由DefaultParameterValidator提供，验证原理通过拦截获取参数的方法。拦截器为ParameterValitationRegister
## 支持的注解 所有验证支持分组验证（Group）
* @FastValidate 启用快速验证
* @Length 验证字符的长度，min 最小长度，max 最大长度
* @Validate 表达式验证 
* @NotNull
* @Max
* @Min
* @Null
* @Pattern
* @Size
* @AssertFasle
* @AssertTrue
* @DecimalMax
* @DecilmalMin
* @Digits
* @Future
* @Past

