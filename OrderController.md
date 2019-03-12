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