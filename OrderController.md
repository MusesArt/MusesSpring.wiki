### listOrder

地址：`api/order/list/{user_id}/{status}/{page}`

方法：`GET`

提交参数说明：

参数：
- `user_id`：用户id
- `status`：状态码
    - `-1`： 全部
    - `0`： 待付款
    - `1`： 待发货
    - `2`： 待收货
    - `3`： 待评价
    - `4`： 已评价
- `page`：页码

返回数据格式：
```
{
    "currentPage": 1,
    "pageSize": 5,
    "pageCount": 4,
    "totalNum": 18,
    "dataList": [
        {
            "id": 1173,
            "orderSN": "dd0c85c4ad424467bb42fbe77fdf1572",
            "tradeNo": null,
            "status": 0,
            "postScript": null,
            "orderAmount": 726,
            "payTime": null,
            "userId": 122,
            "address": "address",
            "orderCommodityModels": [
                {
                    "id": 1177,
                    "number": 1,
                    "orderId": 1173,
                    "commodityId": 3,
                    "price": 248,
                    "title": "title",
                    "brief": "brief",
                    "image": "imageurl"
                },
                {
                    "id": 1178,
                    "number": 1,
                    "orderId": 1173,
                    "commodityId": 15,
                    "price": 478,
                    "title": "title",
                    "brief": "brief",
                    "image": "imageurl"
                }
            ]
        }
    ]
}
```

### addOrder

地址：`api/order/`

方法：`POST`

提交数据格式：
```
ArrayList<Integer> cartIds;
Integer addressId;
Integer userId;
```

返回数据格式：
```
Integer id;
String orderSN; // 订单号
```

### deleteOrder

地址：`api/order/{orderId}`

方法：`DELETE`

返回数据格式：
```
{
    "code": "OK",
    "message": "删除成功",
    "data": null
}
```


### updateOrder

地址：`api/order/{orderId}`

方法：`PUT`

提交数据格式：
```
{
    "status": 1 // 已付款
}
```

返回数据格式：
```
{
    "code": "OK",
    "message": "订单数据更新成功",
    "data": null
}
```

### addOrderDirectly

地址：`api/order/addDirectly`

方法：`POST`

提交数据格式：json
```
int addressId;      // 地址id
String parameter;   // 商品参数，逗号分隔
int commodityId;    // 商品id
int userId;         // 用户id
int number;         // 数量
String message;     // 留言
String detail;      // 详情
```

返回数据格式：
```
Integer id;
String orderSN; // 订单号
```