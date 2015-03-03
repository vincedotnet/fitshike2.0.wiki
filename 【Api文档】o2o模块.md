# 1, 健身房列表及详情 #
## 1.1 pages.gym 健身房列表##

### 请求url： ###

`/pages/gym`

### 传参： ###
```
无
```

### 返回值： ###
```
gymLists : 
[
    {extends BLOCK gymBrief
      timesConsumed: int, //本月在此健身房消费过的次数
    },
    ...
]

canOrder : '', //是否能预定
accountGymStatus : '', //用户账户状态: empty=没买过卡；active=激活可用；frozen=被冻结；expired=已过期
gymTimesMax : int, //（每间健身房）最大能消费的次数
```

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
canOrder : '', //是否能下单
accountGymStatus : '', //
timesConsumed : ''.//
gymTimesMax : '', //
```