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
    {
        id:str, //时间线id
        ct:int ,//时间线发布时间
        userTiny:{extends BLOCK userTiny} ,//发布用户简略信息
        birthType:str,
        birthId:str, //和birthType一起，用于评论时间线。
        type:str, //时间线类型。现在有四种。{user:'用户手动发送的时间线',intentend:'训练计划结束',intentrecord;'开始新的训练计划',intentendcourse:'结束训练计划课程'}
        content:[
            text:str,//时间线的文字内容，可能为空。
            photos:[ //图片数组，都会返回，但只有一级评论才需要处理。
              {  //small是略缩图地址，big是大图地址，只有点击略缩图后才应该download大图
                 'small'=>str, 
                 'big'=>str
               },   
              ...
            ],
            attach:{},//附加数据（如果非用户(type=='user')触发的时间线就会有附加数据。）
        ], 
        likedNum:int, //点赞的用户数目
        isLiked:boolean, //是否点赞了。用于控制心的显示
        likedUser:[//点赞用户列表
            {
                extends BLOCK userTiny
            }
            ...
        ]
    },
    ...
]

totalPage:str,//总页数
```

### 返回处理： ###
返回值 `content` 的处理：主要依据时间线的 `type` 来处理。

如果type=='user',读取`content`中的`text`和`photos`

如果type!='user' 就需要读取`content`中的`attach`的数据。

