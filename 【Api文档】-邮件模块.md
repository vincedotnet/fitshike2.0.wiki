# 1.邮件模块 API  #

### 特殊说明！ ###

用户未读邮件条数 在CMD中返回。参看【全局定义】CMD 未读邮件

## 1.1 letter.sessions邮件会话列表 ##

### 请求url： ###

`/letter/sessions`

### 传参： ###
```
{
  page:'', //页码，如果为空则显示第一页，每页显示5条
}
```

### 返回值： ###
```
sessionLists : [ //会话列表
    Block sessionBrief,
    ....
],

totalPage : str //总的页数。

```



## 1.2 letter.session 邮件会话详情 ##


### 请求url： ###

`/letter/session `

### 传参： ###
```
{
  toUserId : str,//发送用户的id
  page : int //分页的页数
}
```

### 返回值： ###
```
sessionBrief : Block sessionBrief,// 会话信息
msgLists : [ //会话消息列表
    Block letterBrief,
    ....
],
page : int //分页页数

```



## 1.3 letter.post 发送邮件 ##


### 请求url： ###

`/letter/post`

### 传参： ###
```
{
  toUserId : str,  //收件人的用户id
  msg : str //发送的消息内容
}
```

### 返回值： ###
```
letterId : str // 私信的id
```

## 1.4 letter.refresh 会话时定时刷新邮件 ##


### 请求url： ###

`/letter/refresh`

### 传参： ###
```
{
  toUserId : str,  // 收件人的用户id
  letterId : str //最后一条邮件的id
}
```

### 返回值： ###
```
msgLists : [
    Block letterBrief,
    ....
]
```