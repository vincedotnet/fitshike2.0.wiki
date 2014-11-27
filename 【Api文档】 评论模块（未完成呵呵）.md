# 1.评论模块 API (这是插件式模块，能使用于所有可以评论的功能) #
## 1.1 comment.post 提交评论 ##

### 特殊说明！ ###
评论模块的起源（课程，教练，目标等），都是取决于birthType, birthId这两个参数。所以，在需要插入评论模块的页面，server都会先返回birthType, birthId这个参数，client只需要在相应的api中原样回传即可。

### 请求url： ###

`/comment/post`

### 传参： ###
```
{
  birthType:'', 
  birthId:'', 
  parentId:被你回复的父评论的ID,不是回复则不传 
  content:评论内容，需要前端限制字数
}
```

### 返回值： ###
```
无
```

### 返回处理： ###
```
成功的话（code==0），server不返回值。client自行把该条评论拼装到页面上。
```