# 1, 时间线 #
## 1.1 timeline.inbox 用户首页时间线列表##

### 请求url： ###

`/timeline/inbox`

### 传参： ###
```
{
    page: int //分页的页数
}
```

### 返回值： ###
```
list: 
[
    {extends BLOCK timelineBrief
    },
    ...
]

totalPage:str,//总页数
```

### 返回处理： ###
返回值 `content` 的处理：主要依据时间线的 `type` 来处理。

如果type=='user',只需读取`content`中的`text`和`photos`

如果type!='user' 还需要读取`content`中的`attach`的数据。

关于attach的数据。

如果type=='intentend' 或者 type=='intentrecord' 那么attach的数据为 attach:{Block intentBrief}

如果type=='intentendcourse' 那么attach的数据为attach:{Block courseWithPlayDetail}

## 1.2 timeline.outbox 用户个人时间线列表##

### 请求url： ###

`/timeline/outbox`

### 传参： ###
```
{
    page: int //分页的页数
    userId:str //用户id ,可选。
}
```

### 返回值： ###
```
list: 
[
    {extends BLOCK timelineBrief
    },
    ...
]
isMe:boolean,//是否是本人发的时间线。
userStatusBrief:{Block userStatusBrief},
totalPage:str,//总页数
```

### 返回处理： ###

参照 timeline.inbox

## 1.3 timeline.view 查看单条时间线##

### 请求url： ###

`/timeline/view`

### 传参： ###
```
{
    id: str, //时间线id
}
```

### 返回值： ###
```
timelineBrief:{Block timelineBrief}
birthType:str,// 用于评论时间线
birthId:str // 用户评论时间线
```

### 返回处理： ###

无

## 1.4 timeline.post 发布时间线##

### 请求url： ###

`/timeline/post`

### 传参： ###
```
{
    text: str, //时间内容文本
    photo_1:'', //上传的图片id,可选。图片的上传参照`评论模块`特殊说明！！
    photo_2:'', //上传的图片id,可选。
    photo_3:'', //上传的图片id,可选。
    photo_4:'', //上传的图片id,可选。
    photo_5:'', //上传的图片id,可选。
}
```

### 返回值： ###
```
entryId:'', //发布的时间线的id

```

### 返回处理： ###

无

## 1.5 timeline.delete 删除时间线##

### 请求url： ###

`/timeline/delete`

### 传参： ###
```
{
    id: str, //要删除的时间线id
}
```

### 返回值： ###
```
无

```

### 返回处理： ###

无

## 1.6 timeline.follow 关注用户#

### 请求url： ###

`/timeline/follow`

### 传参： ###
```
{
    userId: str, //要关注的用户id
}
```

### 返回值： ###
```
无

```

### 返回处理： ###

无

## 1.6 timeline.unfollow 取消关注用户#

### 请求url： ###

`/timeline/unfollow`

### 传参： ###
```
{
    userId: str, //要取消关注的用户id
}
```

### 返回值： ###
```
无

```

### 返回处理： ###

无

## 1.7 timeline.like 给时间线点赞#

### 请求url： ###

`/timeline/like`

### 传参： ###
```
{
    id: str, //时间线id
}
```

### 返回值： ###
```
likedUser:[
        {Block userTiny}
        ...
    ]

```

### 返回处理： ###

无


## 1.8 timeline.liked 时间线点赞用户（分页）#

### 请求url： ###

`/timeline/liked`

### 传参： ###
```
{
    id: str, //时间线id
    page: int ,//页数
}
```

### 返回值： ###
```
totalNum：int, //总点赞次数
userLists:[{Block userTiny},...], //点赞的用户列表
totalPage:int //总的页数。
```

### 返回处理： ###

总点赞次数可能大于实际的人数。



## 1.9 timeline.recommend 推荐用户列表#

### 请求url： ###

`/timeline/recommend`

### 传参： ###
```
无
```

### 返回值： ###
```
list:[
        {Block userTiny}
        ...
    ]

```

### 返回处理： ###

无

## 1.8 timeline.following我关注的用户列表#

### 请求url： ###

`/timeline/following`

### 传参： ###
```
无
```

### 返回值： ###
```
list:[
        {Block userTiny}
        ...
    ]

```

### 返回处理： ###

无

## 1.9 timeline.follower关注我的用户列表#

### 请求url： ###

`/timeline/follower`

### 传参： ###
```
无
```

### 返回值： ###
```
list:[
        {Block userTiny}
        ...
    ]

```

### 返回处理： ###

无

