### findCommentByCommodityId

地址：`api/comment/{commodityId}/{page}/{filter}`

方法：`GET`

说明：设置某商品下的评论

参数：
- commodityId 商品id
- page 第几页
- filter 过滤器
  - 所有评论：filter=none
  - 好评：filter=good
  - 中评：filter=middle
  - 差评：filter=bad
  - 带图评论：filter=withImage



返回数据格式：
```
{
    "code": "OK",
    "message": "获取评论列表成功",
    "data": {
        "currentPage": 1,
        "pageSize": 10,
        "pageCount": 6,
        "totalNum": 60,
        "dataList": [
            {
                "id": 61,
                "head": "https://s1.ax1x.com/2018/06/22/PpyFQ1.jpg",
                "username": "xiulan46",
                "date": 1546531200000,
                "praise": 0,
                "content": "已上墙，效果不错",
                "commodityInfo": "颜色分类:18框鹿角钟Family白原灰+白色钟（原木鹿角）",
                "images": [
                    "http://img.alicdn.com/imgextra/i4/0/O1CN01GfvTwF1W2NkSGEabL_!!0-rate.jpg",
                    "http://img.alicdn.com/imgextra/i3/0/O1CN0141afDy1W2NkSrH8UV_!!0-rate.jpg",
                    "http://img.alicdn.com/imgextra/i4/0/O1CN01ebEXtV1W2NkTd5rXX_!!0-rate.jpg"
                ],
                "star": 5,
                "orderCommodityId": null,
                "userId": null,
                "commentId": null
            }, ...
        ]
    }
}
```

### addComment

地址：`api/comment/`

方法：`POST`

说明：为某个订单商品评论

参数：
- content 评论内容
- orderCommodityId 订单商品id
- star 用户评分

发送数据格式：
```
{
    "content":"测试",
    "orderCommodityId":1159,
    "star":5
}
```

返回数据格式：
```
{
    "code": "OK",
    "message": "请勿重复评论",
    "data": null
}
```


### deleteComment

地址：`api/comment/`

方法：`DELETE`

说明：删除某个订单商品的评论

参数：
- orderCommodityId 订单商品id

发送数据格式：
```
{
    "orderCommodityId":1159,
}
```

返回数据格式：
```
{
    "code": "OK",
    "message": "删除评论成功",
    "data": null
}
```