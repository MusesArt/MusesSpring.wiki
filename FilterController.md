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

数据格式：
```
{
    "currentPage": 1,
    "pageSize": 10,
    "pageCount": 1,
    "totalNum": 1,
    "dataList": [
        {
            "ownerId": 1,
            "uploadId": null,
            "filterName": "1",
            "state": null,
            "coverImage": "1",
            "brushSize": null,
            "brushIntensity": null,
            "smooth": null,
            "publishData": 1551281040000,
            "schedule": null
        }
    ]
}
```

