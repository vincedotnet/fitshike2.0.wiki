## 1.1 photo.tmp.upload 临时图片上传 ##

### 特殊说明！ ###

### 请求url： ###

`/photo/tmp/upload`

### 传参： ###
```
{
  photoKey:'',  //说明这次上传图片的参数key是什么
  上传图片：(可选)。文件形式下key=[photoKey], base64形式下key=[photoKey]_str。两种只能传一种。文件格式限制在jpg(jpeg),png, 大小限制在2M，尺寸限制在1280以下。
}
```

### 返回值： ###
```
photoId :'', //上传成功的图片ID
```
