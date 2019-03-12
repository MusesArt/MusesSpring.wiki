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