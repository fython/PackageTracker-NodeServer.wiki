欢迎来到水表助手推送服务的 Wiki！

# API

推送服务目前提供下列几种 API：

- [订阅类](./API---Subscribe)
- [查询类](./API---Query)

# Model

服务器一般会返回 JSON 格式的数据，如有特殊情况将在接口备注说明。

基本 JSON 对象含有 `message: string` 以及 `code: int`，表示接口调用结果。

对象中还会含有其它 JSON 对象：

- [Package](./Model---Package)
- [Status](./Model---Status)