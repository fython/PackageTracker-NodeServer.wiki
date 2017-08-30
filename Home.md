欢迎来到水表助手推送服务的 Wiki！

# API

推送服务目前提供下列几种 API：

## 订阅类

订阅类 API 使用前必须先对设备进行注册

### 注册设备： /subscribe/register

**请求方式:** POST

**请求体字段:**

Content-Type: `application/x-www-form-urlencoded`

|名称|说明|
|----|----|
|token|设备唯一实例 ID|

**返回值:**

基本 JSON 对象（`message: string` 和 `code: int`）

|Code|对应解释|
|----|--------|
|0|成功|
|-1|内部错误|
|-3|缺少参数|

### 添加新的包裹： /subscribe/add

**请求方式:** POST

**请求体字段:**

Content-Type: `application/x-www-form-urlencoded`

|名称|说明|
|----|----|
|token|设备唯一实例 ID|
|id|包裹号码|
|com|包裹运送公司代码 (可选)|

**返回值:**

基本 JSON 对象（`message: string` 和 `code: int`）

|Code|对应解释|
|----|--------|
|0|成功|
|1|包裹已被添加|
|-1|无法新增包裹|
|-2|设备未注册|
|-3|缺少参数|

### 移除包裹： /subscribe/remove

**请求方式:** POST

**请求体字段:**

Content-Type: `application/x-www-form-urlencoded`

|名称|说明|
|----|----|
|token|设备唯一实例 ID|
|id|包裹号码|

**返回值:**

基本 JSON 对象（`message: string` 和 `code: int`）

|Code|对应解释|
|----|--------|
|0|成功|
|-1|无法移除包裹|
|-2|设备未注册|
|-3|缺少参数|

### 同步包裹列表（覆盖原有数据）： /subscribe/sync

**请求方式:** POST

**查询字段:**

- token: 设备唯一实例 ID

**请求体字段:**

Content-Type: `application/json`

`单号+运送公司代码` （若不知公司代码则省略 `+`）字符串组成的 JSON 数组

**返回值:**

基本 JSON 对象（`message: string` 和 `code: int`）

|Code|对应解释|
|----|--------|
|0|成功|
|-1|内部错误|
|-2|设备未注册/无效数据|
|-3|缺少参数/需要提交正确的 JSON|