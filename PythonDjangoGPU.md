### create_filter
地址：`http://art.deepiceream:7003/api/createFilter`

方法：`POST`

发送数据格式：
```
{
    'filter_name': 'filter_name',       # 滤镜名称
    'user_id': 1,                       # 用户id
    'style_template': base64_data,      # base64格式图片，自动中心裁剪，注意为RGB三通道图片
    'brush_size': 768,                  # 笔刷大小，共三个级别可设置256、512、768
    'brush_intensity': 1000,            # 风格强度，100到1000，默认400
    'smooth': 1000                      # 平滑度，0-1000，默认0
}
```


返回数据格式：
```
{
    'image': "http://art.deepicecream.com:7004/images/xxxxx.jpg"
}
```
