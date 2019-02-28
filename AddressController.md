### setDefaultAddress
地址：`api/address/default`

方法：`POST`

说明：设置某用户的某条地址为默认地址

发送数据格式：
```
{
    "userId":3, // 用户id
    "id":2      // 地址id
}
```

返回数据格式：
```
{
    "code": "OK",
    "message": "设置默认地址成功",
    "data": null
}
```

### getDefaultAddress
地址：`api/address/default/{userId}`

方法：`GET`

说明：设置某用户的默认地址

返回数据格式：
```
{
    "code": "OK",
    "message": "获取默认地址成功",
    "data": {
        "id": 2,
        "province": "福建省",
        "city": "深圳市",
        "district": "山亭区",
        "address": "谈路E座",
        "signerName": "咎斌",
        "signerMobile": "15948477495",
        "userId": 3,
        "defaultAddress": true
    }
}

{
    "code": "ERROR",
    "message": "未设置默认地址",
    "data": null
}
```