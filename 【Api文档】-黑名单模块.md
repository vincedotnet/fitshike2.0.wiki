# 1.黑名单模块 API  #

## 1.1 blacklist.add 将用户添加到黑名单 ##

### 请求url： ###

`/blacklist/add`

### 传参： ###
```
{
  userId:str , //要添加到黑名单的用户的id
}
```

### 返回值： ###
```
无
```

## 1.2 blacklist.remove 将用户移除黑名单 ##

### 请求url： ###

`/blacklist/remove`

### 传参： ###
```
{
  userId:str , //要移出黑名单的用户的id
}
```

### 返回值： ###
```
无
```


## 1.3 blacklist.lists 黑名单用户列表 ##

### 请求url： ###

`/blacklist/lists`

### 传参： ###
```
{
  page:int , //请求的页数，默认是1
}
```

### 返回值： ###
```
userLists:[ //黑名单用户列表
    Block userTiny,
    ....
],
totalPage : int //总的页数
```


