### create_filter
地址：`http://art.deepicecream.com:7003/api/createFilter`

方法：`POST`

发送数据格式：
```
{
    "filter_name": "filter_name",       # 滤镜名称
    "user_id": 1,                       # 用户id
    "style_template": "base64_data",    # base64格式图片，自动中心裁剪，注意为RGB三通道图片
    "brush_size": 512,                  # 笔刷大小，共三个级别可设置256、512、768，默认512
    "brush_intensity": 400,            # 风格强度，100到1000，默认400
    "smooth": 0                      # 平滑度，0-1000，默认0
}
```

返回数据格式：
```
根据response的HTTP状态判断
```

### filter_list
地址：`http://art.deepicecream.com:7003/api/filter/list?user_id=122`

方法：`GET`

返回数据格式：
```
{
    "status": "OK",
    "message": "...",
    "data":[
        {
            "id": ...,
            "style_template": ..., // base64
            "name": ...,
            "state": ...,
            "schedule": ...
        }
    ]
}
```

