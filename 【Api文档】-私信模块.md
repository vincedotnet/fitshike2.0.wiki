# 1.私信模块 API  #

### 特殊说明！ ###

用户未读私信条数 在CMD中返回。参看【全局定义】CMD 未读私信

## 1.1 feed.lists 私信列表 ##

### 请求url： ###

`/feed/lists`

### 传参： ###
```
{
  page:'', //页码，如果为空则显示第一页，每页显示5条
}
```

### 返回值： ###
```
feeds : {
 [
  {
    id:'' 
    type:'', //私信类型分为全局消息（global）和普通系统消息（system）
    from:'', 有两种类型，一种来自系统，返回系统消息，另外一种显示用户名
    to:'',//用户id或者为空
	start:'',//私信发送的时间 单位为秒
    title:'',//私信标题
    userBrief : Block userTiny//如果可以回复那么就显示要回复的用户的数据
    replyAble : true, //是否可以回复。移动端显示回复按钮。
  }
  ...
 ]
}
totalPage:'',//总页数
```



## 1.2 feed.view 私信详情 ##


### 请求url： ###

`/feed/view`

### 传参： ###
```
{
  id:'',//私信id
}
```

### 返回值： ###
```
feed : {
    id:'' 
    type:'', //私信类型
    from:'', 有两种类型，一种来自系统，返回系统消息system，另外一种显示用户名
    to:'',//用户id或者为空
	start:'',//私信发送的时间，单位为秒
    title:'',//私信标题
    content:'',//私信内容
    userBrief : Block userTiny//如果可以回复那么就显示要回复的用户的数据
    replyAble : true, //是否可以回复。移动端显示回复按钮。
}
```



## 1.3 feed.read 标记私信为已读 ##


### 请求url： ###

`/feed/read`

### 传参： ###
```
{
  id:'',  //私信id
}
```

### 返回值： ###
```
无
```

## 1.4 feed.delete 删除私信 ##


### 请求url： ###

`/feed/delete`

### 传参： ###
```
{
  id:'',  //私信id
}
```

### 返回值： ###
```
无
```

## 1.5 feed.sendUser给用户发私信 ##


### 请求url： ###

`/feed/sendUser`

### 传参： ###
```
{
  userId:str,  //用户id
  title:str，//私信标题
  content:str,//私信内容
}
```

### 返回值： ###
```
feedId:str //私信id
```


