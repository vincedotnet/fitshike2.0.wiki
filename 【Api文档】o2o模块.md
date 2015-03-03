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

### 返回处理： ###
```
无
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

# 2, 使用消费码 #
## 2.1 account.gymorder.make 生成消费码##

### 请求url： ###

`/account/gymorder/make`

### 传参： ###
```
withPhone: boolean, //默认都=true，只有当用户明确点击了“暂不输入手机号”时才设置为false
phone: int, //（可选）手机号码，何时弹出手机号输入框参看返回值result
```

### 返回值： ###
```
result: int, // =0为成功； =1为要求输入手机号
gymOrderBrief: 
phone: int, //（可选）， 用户的当前手机号码
```

### 返回处理： ###
```
无
```