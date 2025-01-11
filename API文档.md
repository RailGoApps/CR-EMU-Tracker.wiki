# 本页施工尚未完成，可能随代码变更而变化，请注意观察更新

### 地址
`GET https://crtracker.azteam.cn/api/query`

### 参数

`keyword`: `String` 查询关键词，可以是车组号和车次。

`future`: `Boolean` 是否查询未来开行的车次，默认为`true`。可接受的值包括`true` `True` `1`。

### 返回
返回一组JSON数据，参见下方示例。

### 示例

Request: `GET https://crtracker.azteam.cn/api/query?keyword=CR400BF-5033&future=true`
Response: 
```
{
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
        },
        ......
    ],
    "success": true
}
```

### 注意事项

请勿过度使用本服务。本服务的CDN较为严格，发出过多请求造成无意的DoS攻击可能会致使您的IP地址被封禁，服务崩溃或CDN保护额被扣光。如果你需要源头大量数据，请自行部署。