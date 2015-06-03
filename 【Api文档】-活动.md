## 1.1 1元体验购买页面 ##

### 请求url： ###

`/event/yuantiyan/view`

### 特殊说明： ###

这里还需要把显示用户一卡通状态的地方根据userBrief的account值来修改相应显示文字

### 传参： ###
```
无
```

### 返回值： ###
```
expired:boolean  //活动是否过期
itemId:str //调用购买接口的id，拿这个id和往常一模一样调用支付宝购物接口和返回处理即可
needPhone:boolean //如果=true，“点击支付的时候“就要弹出绑定手机窗口
```

## 1.2 邀请活动首页 ##

### 请求url： ###

`/event/referral/view`

### 传参： ###
```
无
```

### 返回值： ###
```
expired:boolean  //活动是否过期
referralCode:str //用户的推荐码
awardCoin:str //活动奖励钱数目。如果是0或者expired=true，应该展示无奖励状态界面

eventRegister: { //注册活动的数据
  expired:boolean //是否过期
  awardCoin:str //奖励钱数目
}
```

## 2.1 banner幻灯片 ##

### 请求url： ###

`/event/slide`


### 传参： ###
```
无
```

### 返回值： ###
```
ads: {BLOCK AdBrief}
```