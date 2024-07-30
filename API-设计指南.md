# API 设计指南

## Overview
本文档重点讨论团队开发 API 时应该遵守的规范。最主要的部分集中在 Endpoint 和结果数据的命名以及其他约定。
请大家在开发维护 API 时务必遵守此规范，如有建议请在文档后提出。

## Endpoint
### Method
- **GET**：读取数据
- **PUT**：修改数据，幂等，根据实际情况可以选择整体替换或字段级别的更新。
- **POST**：新增数据或复杂的修改数据，不幂等。
- **DELETE**：删除数据
- **PATCH**：不予使用
- **OPTION**：框架自动响应，比如在 CORS 判定时

### Naming
- 路径（path）和路径参数（path param）只能用小写字母，数字和破折号（-）。  
  ✔️  `GET /validator/utxo-consensus`  
  ❌  `GET /validator/utxoConsensus`
- 查询参数（Query Param）允许使用 camelCase。  
  ✔️  `GET /synchronizer?poolId=3`
- 使用名词表示资源  
  ✔️  `GET /validator`
- path 中的 id 变量，一定要是前边这个实体的 id，不能是别的 id。  
  ✔️  `GET /user/:id`
- 资源可以有层级，一般下层资源在父级的单数后  
  ✔️  `GET /user/:id/management`

### Request
- **查询参数**：命名应遵循 camelCase。当查询条件是列表时，遵循 OpenAPI 规范，使用多次声明，不要使用分隔符模式。  
  ✔️  `GET ?poolId=3`  
  ✔️  `GET ?poolId=1&poolId=2&poolId=3`  
  ❌  `GET ?poolId=1,2,3`  
- **排序**：使用以下模式；`order` 可以是 `desc` 或 `asc`，不传则默认为 `asc`。  
  ✔️  `GET ?sort=createdAt&order=desc`  
- **分页**：用户文档中有说明，优先使用瀑布流模式；业务确实有需求时，可以使用翻页模式。

### Response
- **状态码**：
    - **200 OK**：默认情况，除以下情况外。
    - **201 Created**：当 POST 创建某物时，此 API 不是幂等的，不能重复调用。
    - **202 Accepted**：服务器已接收您的请求，并将异步处理。
    - **204 No Content**：用于 PUT 和 DELETE，服务器没有其他回复。
- **错误**：
    - **400 Bad Query Param or Request Body**：客户端错误。
    - **401 Authentication Error**：仅在请求中不包含令牌或令牌已过期时触发。
    - **403 Forbidden**：您没有权限操作此资源。
    - **404 Not Found**：仅适用于包含 id 的端点。
    - **429 Rate Limit Exceeded**。
    - **500 Internal Server Error**：服务器或基础设施问题。

### Header
与数据实体无关的信息都在头部中返回，尽量重用[标准Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)。  
在标准Header之外的，我们用如下命名格式定义：`X-Custom-Header`。
自定义头部包括：  
- **X-Height**：这个结果包含的信息是在这个区块高度的。
- **X-Source**：当值为 'cache' 的时候，表明是 API 层的缓存。
- **X-Cached-At**：上述缓存的创建时间。

### Body
- 除第三方服务有要求或者需要返回下载链接/图片外，返回数据时一律使用 JSON 编码。
- 单个实体直接返回 Object。
- 列表直接返回 Array。
- 非实体数据信息，使用头部返回，不要使用正文。

**目前用的nestjs框架在Body内包了一层data,code,message，暂时可以先不改。**
```json
{
    "data": {
        "items": [
            {
                "synchronizer": "spider.sat",
                "syncedBlocks": 0,
                "lastRewarded": "0",
                "totalReward": "0.00000000"
            },
            {
                "synchronizer": "xsatsync.sat",
                "syncedBlocks": 0,
                "lastRewarded": "0",
                "totalReward": "0.00000000"
            }
        ],
        "meta": {
            "totalItems": 2,
            "itemCount": 2,
            "itemsPerPage": 10,
            "totalPages": 1,
            "currentPage": 1
        }
    },
    "code": 200,
    "message": "success"
}
```

#### Body Field Type
##### Naming
JSON key 使用小写驼峰 camelCase
##### Time
Use RFC3339 string, don’t use unix timestamp or other format.
```json
{
  "craetedAt": "2022-09-30T10:57:10.023Z"
}
```

## Version
我们选择使用 URL 中的版本号来维护 API 的大版本。  
`https://api3.exactsat.io/v1/synchronizer/list`  
**小版本更新原则：**  
主网上线后，千万不要删除字段和改变字段名称和类型，保持只增加字段就可以保持小版本的向前兼容。
