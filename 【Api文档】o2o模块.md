# 1, 健身房列表及详情 #
## 1.1 pages.gym 健身房列表##

### 请求url： ###

`/pages/gym`

### 传参： ###
```
cityId: //城市ID
```

### 返回值： ###
```
gymLists : 
[
    {extends BLOCK gymBrief
      timesConsumed: int, //（可选）。 canOrder=true的时候才返回。本月在此健身房消费过的次数
    },
    ...
]

canOrder : '', //是否能预定
accountGymStatus : '', //用户账户状态: empty=没买过卡；active=激活可用；frozen=被冻结；expired=已过期
gymTimesMax : int, //（每间健身房）最大能消费的次数
```

### 返回处理： ###
点击“去健身”按钮的处理：

  1，判断用户是否登录了，否则去注册or登录（移动端则判断是否匿名）。注意所有端都必须带上当前页的路径和参数，以便跳回。例如http://www.fitshike.com/login?goto=http%3A%2F%2Fwww.fitshike.com%2Fgym%2Fview%3FgymId%3D54dc5d08420782c00a8b4589

  2，如果canOrder=true, 则请求account.gymorder.make； 否则根据accountGymStatus的各种状态来给出交互信息。（具体再定）


## 1.2 gym.view 健身房详情##

### 请求url： ###

`/gym/view`

### 传参： ###
```
{gymId:''} //健身房id
```

### 返回值： ###
```
gymDetail : {BLOCK gymDetail}
visitors :{//去过健身房总数，以及用户列表
    visitorNum:int,//健身房去过的次数
    userList:[//用户列表
        0=>Block userTiny,
        ...
    ],
},
canOrder :boolean, //同pages.gym
accountGymStatus : '', //同pages.gym
timesConsumed : int, //同pages.gym
gymTimesMax : '', //同pages.gym
birthType:'' //用来评论和点赞
birthId:'' //用来评论和点赞
canLike :boolean, //当前用户可以点赞
liked :boolean, //为true则点亮赞图标
```

# 2, 使用消费码 #
## 2.1 account.gymorder.make 生成消费码##

### 请求url： ###

`/account/gymorder/make`

### 传参： ###
```
gymId: ''  //健身房ID
```

### 返回值： ###
```
result: int, // =0为成功； 
gymId: '' //原样返回
successMsg:'' //带指令消息
```

### 返回处理： ###

result=0的处理： 把successMsg直接渲染出来。

result=1:要求输入手机号码

result=2:empty

result=3:expired

result=4:frozen