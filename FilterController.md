本模块提供与滤镜相关操作的API

### findFilterList
地址：`api/filter/{key}/{id}/{page}`

方法：`GET`

参数：
- key：
    - category 根据类别id获取滤镜列表（查看某类别下的滤镜）
    - user     根据用户id获取用户列表（某用户查看自己训练的滤镜）
- id：根据key表示不同的id
- page：第几页

返回数据格式：
```
{
    "currentPage": 1,
    "pageSize": 10,
    "pageCount": 1,
    "totalNum": 1,
    "dataList": [
        {
            "ownerId": 1,
            "uploadId": 1,
            "filterName": "1",
            "coverImage": "1",
            "brushSize": 1,
            "brushIntensity": 1,
            "smooth": 1,
            "publishData": 1551281040000,
            "vipOnly": false
        }
    ]
}
```

### addFilter

地址：`api/filter/`

方法：`POST`

参数：
- ownerId 滤镜创建者的id，即userId
- uploadId GPU服务器给每个滤镜分配的唯一标识符
- filterName 滤镜名称
- coverImage 封面图像
- brushSize 笔刷大小
- brushIntensity 笔刷强度
- smooth 平滑度

发送数据格式：
```
{
    "ownerId":1,
    "uploadId":2,
    "filterName":"测试滤镜",
    "coverImage":"test.jpg",
    "brushSize":512,
    "brushIntensity":400,
    "smooth":200
}
```

返回数据格式：
```
{
    "code": "OK",
    "message": "添加滤镜成功",
    "data": null
}
```

### deleteFilter

地址：`api/filter/{id}`

方法：`DELETE`

参数：id 待删除滤镜的id

返回数据格式：
```
{
    "code": "OK",
    "message": "删除滤镜成功",
    "data": null
}
```

### updateFilter

地址：`api/filter/{id}`

方法：`PUT`

参数：id 滤镜id

发送数据格式：
```
{
    "filterName":"测试滤镜123",
    "coverImage":"test.jpg",
    "description":"..."
}
```

返回数据格式：
```
{
    "code": "OK",
    "message": "更新滤镜成功",
    "data": null
}
```

### findFilterById

地址：`api/filter/{id}`

方法：`GET`

参数：id 滤镜id

返回数据格式：
```
{
    "code": "OK",
    "message": "加载成功",
    "data": {
        "ownerId": null,
        "uploadId": null,
        "filterName": "测试滤镜123",
        "coverImage": "test.jpg",
        "brushSize": null,
        "brushIntensity": null,
        "smooth": null,
        "publishData": null,
        "description": "...",
        "vipOnly": null
    }
}
```

### searchFilters

地址：`api/filter/search`

方法：`POST`

参数：
```
Integer size;     // 每页数量
Integer sortType; // 排序方法（暂时没用）
Boolean asc;      // 正序倒序（暂时没用）
String keyword;   // 搜索关键词
Integer page;     // 第几页
```
提交数据格式：
```
{
	"size":10,
    "page":1,
    "keyword":"..."
}
```

返回数据格式：
```
{
    "currentPage": 1,
    "pageSize": 10,
    "pageCount": 1,
    "totalNum": 1,
    "dataList": [
        {
            "ownerId": null,
            "uploadId": null,
            "filterName": "测试滤镜123",
            "coverImage": "test.jpg",
            "brushSize": null,
            "brushIntensity": null,
            "smooth": null,
            "publishData": null,
            "description": "...",
            "vipOnly": null
        }
    ]
}
```

### useFilter

地址：`api/filter/use/{upload_id}`

方法：`GET`

返回数据格式：
```
{"code":"ERROR","message":"该滤镜不存在","data":null}
{"code":"OK","message":"使用记录添加成功","data":null}
```