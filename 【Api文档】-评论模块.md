# 1.评论模块 API (插件式模块，使用于所有可评论的页面) #
## 1.1 comment.post 提交评论 ##

### 特殊说明！ ###
评论模块的起源（课程，教练，目标等），都是取决于birthType, birthId这两个参数。所以，在需要插入评论模块的页面，server都会先返回birthType, birthId（！名称不一定是它们）这个参数，client只需要在相应的api中原样回传即可。

上传图片方法：5张图片需要逐次调用photo.tmp.upload接口来上传，每次上传成功后会返回该图片ID，最后用户提交评论的时候连同图片ID一起提交，提交参数为photo_1=id1&photo_2=id2&...。

### 请求url： ###

`/comment/post`

### 传参： ###
```
{
  birthType:'', 
  birthId:'', 
  parentId:(可选)。被你回复的父评论的ID,不是回复则不传 
  content:评论内容，需要前端限制字数
}
```

### 返回值： ###
```
commentId :'', 发表的评论的ID
```

### 返回处理： ###
```
成功的话（code==0），client自行把该条评论加上返回的ID拼装到页面上。
```

## 1.2 comment.lists 评论列表 ##

### 特殊说明！ ###
进入起源页面的时候，评论列表是没有页数来构造页码控件的，这时client端只需要先请求一次第一页（page=1），然后用返回的pageTotalNum先构造页码控件即可。详细规则参看返回值。

### 请求url： ###

`/comment/lists`

### 传参： ###
```
{
  birthType:'', 
  birthId:'', 
  page:页数
}
```

### 返回值： ###
```
birthType:'',   原样返回
birthId:'',    原样返回
refreshPageTotal : 布尔值，true表示这次会返回页码总数，client可以拿来重构页码
pageTotalNum : 页码总数，只有refreshPageTotal = true的时候才是正确的值
totalNum : int, 一级评论总数
comments : {
 [
  {
    id:'' 
    content:'' //评论内容
    userBrief:{ }  //用户数据block
    atId:'' //可选。 父评论的用户ID。
    atName:'' //可选。 父评论的用户名
    postTime:'' //评论时间戳。
    photos:[ //图片数组，都会返回，但只有一级评论才需要处理。
      {  //small是略缩图地址，big是大图地址，只有点击略缩图后才应该download大图
         'small'=>'', 
         'big'=>''
       },   
      ...
    ]
    descentTotal:int  //二级评论的总数
    descents:{ //二级评论的列表。数据和一级评论一样（没有descents。）。client判断 数组长度<descentTotal 的时候，显示"更多评论"的链接，点击后请求comment.descents接口。
     [
      {
         ...
      },
      ...
     ]
    }
  },
  ...
 ]
}
```

### 返回处理： ###
```
参见refreshPageTotal这个返回值的说明
```

## 1.3 comment.descents 二级评论列表 ##

### 特殊说明！ ###
二级评论和一级评论的显示逻辑是不一样的，具体看现成网站例子或者相关文档

### 请求url： ###

`/comment/descents`

### 传参： ###
```
{
  godFatherId:'',  //所属一级评论的ID
  offset:'',   //（可选）。偏移数，例如=5的时候，将返回第6条及之后的评论
}
```

### 返回值： ###
```
comments : { //和一般的评论返回数据相同，没有descents。
 [
   {
      ...
   },
   ...
 ]
}
```
