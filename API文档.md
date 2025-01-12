# 本页施工尚未完成，可能随代码变更而变化，请注意观察更新

### 请求地址

`GET https://crtracker.azteam.cn/api/query`

### 请求参数

参数名 | 类型 | 是否必填 | 默认值 | 说明
-- | -- | -- | -- | --
keyword | String | 是 | None | 查询关键词。可以是车组号或列车号。
future | Boolean | 否 | true | 是否查询未来的列车时刻。可接受值：true，True，1。

### 使用示例
#### 请求示例
`GET https://crtracker.azteam.cn/api/query?keyword=CR400BF-5033&future=true`
#### 响应示例
```{
    "data": [
        {
            "runDate": "2025-01-11 20:42",
            "trainCode": [
                "CR400BF-5033"
            ],
            "trainNum": [
                "G8829"
            ]
        },
        {
            "runDate": "2025-01-11 18:33",
            "trainCode": [
                "CR400BF-5033"
            ],
            "trainNum": [
                "G8810"
            ]
        },
        {
            "runDate": "2025-01-11 16:12",
            "trainCode": [
                "CR400BF-5033"
            ],
            "trainNum": [
                "G8809"
            ]
        }
    ],
    "success": true
}
```
### 注意事项
为防止过度使用和攻击，服务实施了严格的 CDN 保护。虽然服务端并未限速，但过多的请求可能会触发 CDN 端 DoS 保护机制，导致 IP 被封禁或服务中断。如果您需要大量数据，请考虑部署自己的服务实例，以避免消耗服务配额。