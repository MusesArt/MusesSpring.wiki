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

地址：`api/comment/{orderCommodityId}`

方法：`DELETE`

说明：删除某个订单商品的评论

参数：
- orderCommodityId 订单商品id

返回数据格式：
```
{
    "code": "OK",
    "message": "删除评论成功",
    "data": null
}
```

### findCommentByOrderCommodityId

地址：`api/comment/{orderCommodityId}`

方法：`GET`

说明：获取某个订单商品的评论

参数：
- orderCommodityId 订单商品id

返回数据格式：
```
{
    "code": "OK",
    "message": "获取评论成功",
    "data": {
        "id": 997,
        "head": "https://s1.ax1x.com/2018/06/22/Pp6Vcn.jpg",
        "username": "junkong",
        "date": 1545753600000,
        "praise": 0,
        "content": "大师画作，真的就是不太一样，不是美术生，但是看着就是舒心，意境很好，挂在家里很养眼，和家里的装修很配，老公夸我眼光不错，看了这么多家，还是很有用的",
        "commodityInfo": "颜色分类:春华泛舟白T",
        "images": [],
        "star": 5,
        "orderCommodityId": 1000,
        "userId": 89
    }
}
```

### addPraiseByCommentIdAndUserId

地址：`api/comment/praise`

方法：`POST`

说明：给某个评论点赞

参数：
- userId 用户id
- id 评论id

发送数据格式：
```
{
    "userId":97,
    "id":1104
}
```

返回数据格式：
```
{
    "code": "OK",
    "message": "点赞成功",
    "data": null
}
```


### deletePraiseByCommentIdAndUserId

地址：`api/comment/praise`

方法：`DELETE`

说明：取消某个评论点赞

参数：
- userId 用户id
- id 评论id

发送数据格式：
```
{
    "userId":97,
    "id":1104
}
```

返回数据格式：
```
{
    "code": "OK",
    "message": "取消点赞成功",
    "data": null
}
```

### getCommentInfoByCommodityId

地址：`api/comment/{commodityId}/count`

方法：`GET`

说明：获取某商品下评论的统计数据，即好评、差评、中评、带图评的数量

参数：
- commodityId 商品id

返回数据格式：
```
{
    "code": "OK",
    "message": "获取评论信息成功",
    "data": {
        "withImageCount": 26,
        "goodCount": 58,
        "middleCount": 1,
        "badCount": 1
    }
}
```
