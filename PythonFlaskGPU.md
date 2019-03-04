### transfer
地址：`http://art.deepiceream:7004/api/transfer`

方法：`POST`
提交参数：
- `image_base64`: base64格式图像，分辨率最大为1000*1500
- `upload_id`: 滤镜信息中的upload_id

返回数据格式：
```
{
    'image': "http://art.deepicecream.com:7004/images/xxxxx.jpg"
}
```
