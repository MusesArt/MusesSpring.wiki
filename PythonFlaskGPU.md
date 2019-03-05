### transfer
地址：`http://art.deepicecream.com:7004/api/transfer`

方法：`POST`
文件：使用`multipart/form-data`上传图像，名称为`file`
其它参数：
- `upload_id`: 滤镜信息中的upload_id

返回数据格式：
```
{
    'image': "http://art.deepicecream.com:7004/images/xxxxx.jpg"
}
```
