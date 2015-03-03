# 1, pages.gym , gym.view 页面#
## 1.1 pages.gym 页面##

### 请求url： ###

`/pages/pages`

### 传参： ###
```
无
```

### 返回值： ###
```
gymLists : 
[
    {BLOCK gymBrief},
    ...
]

canOrder : '', //是否能下单
accountGymStatus : '', //
gymTimesMax : '', //
```

## 1.2 gym.view 页面##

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