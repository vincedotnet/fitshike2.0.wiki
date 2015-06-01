## 1.0 wallet.records 余额明细列表 ##


### 请求url： ###

`/wallet/records`

### 传参： ###
page : 页码

### 返回值： ###
```
wealthBrief: {Block wealthBrief}
walletRecords: [{Block walletRecord}, ...]
refreshPageTotal:布尔值，true表示这次会返回页码总数，client可以拿来重构页码
pageTotalNum:页码总数，只有refreshPageTotal = true的时候才是正确的值
```
