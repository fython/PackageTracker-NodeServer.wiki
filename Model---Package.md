# Package 对象

记录包裹信息

|字段名|类型|说明|
|------|--|----|
|message|string|接口消息|
|id|string|包裹单号|
|company|string|包裹运送公司代号|
|statusCode|string|接口状态代码 (200 = 成功)|
|state|string|包裹状态|
|isChecked|boolean|是否已签收|
|data|[Status](./Model---Status) 数组|包裹详情列表|
|updateTime|date|更新时间|