## 1.1 支付数据##
### 请求url： ###

`/payment/order/checkout`

### 传参： ###
```
itemId:str //(可选)。 指定当前的商品是哪个。不传的时候默认显示月卡
```

### 返回值： ###
```
info: {
    itemId:str ,//支付接口需要用到的产品的id,比如`i_card_month`
    introText:str ,// 一卡通介绍文字
    originalPrice:str, //原价
    currentPrice:str ,//现价
}
wealthBrief: {Block wealthBrief}
canUseCoupon:boolean //=true才显示使用优惠码的选框
canUseWallet:boolean //=true才显示使用余额支付的选框
needPhone:boolean //如果=true，“点击支付的时候“就要弹出绑定手机窗口

```

### 返回处理： ###

无

## 1.1.1 获取最终价格信息##
### 请求url： ###

`/payment/price/final/get`

### 传参： ###
```
itemId: //商品ID
coupon: //（可选）如果使用了优惠码就传优惠码
useWallet: //（可选）如果使用了钱包就传数字1
```

### 返回值： ###
```
finalPriceBrief: {Block finalPriceBrief}
```

### 返回处理： ###
拿finalPriceBrief做最终价格和优惠信息的显示。用户点击支付后，如果使用了钱包余额就必须把finalPriceBrief的walletCoin值传到支付接口


## 1.2 支付订单##
### 请求url： ###

`/payment/order/alipaynative`

### 传参： ###
```
{
    id: ,//可以传递的参数 月卡为`i_card_month` 年卡为`i_card_long`
    coupon: //（可选）优惠券。
    walletCoin: //（可选）余额，从finalPriceBrief的walletCoin值获取
}
```

### 返回值： ###
```
go:int //当go=1，正常下订单。 当go=2，直接跳到支付成功页面并正常请求/payment/order/status
orderId:str //（可选）当go=2的时候才返回，请求/payment/order/status接口用
requestData: { //(可选)只有go=1的时候才返回。！！！注意2.7以上的app版本返回一个字符串。
    service:str ,//接口名称 固定为 `mobile.securitypay.pay`
    partner:str ,// 合作者身份id
    _input_charset:str, //默认为 `utf-8`
    notify_url:str, //服务器异步通知页面路径
    out_trade_no:str,//商户网站唯一订单号
    subject:str, //商品名称
    payment_type:str, //支付类型，默认为`1`
    seller_id:str, //卖家支付宝账号
    total_fee:float,//总金额，精确到元.例如0.01
    sign:str,//签名
    sign_type:str,//签名方式，默认`rsa`
    body:str //商品详情
}

```

### 返回处理： ###

拿到返回之后构建原生请求支付宝接口。
支付成功之后，请求订单确认的接口

## 1.3 确认订单##
### 请求url： ###

`/payment/order/status`

### 传参： ###
```
{
    orderId: str ,//订单id，为服务器返回的out_trade_no
}
```

### 返回值： ###
```
orderError:int //值为0或者1
orderStatus:str //值为consumed或者newly
successMsg:str //订单成功的提示语
userBrief:{BLOCK userBrief}

```

### 返回处理： ###

1. 如果orderError==0 并且 orderStatus==consumed 表示支付成功，输出successMsg

2. 如果orderError==0 并且 orderStatus==newly 如果订单正在创建中，2秒后需要再次请求订单确认的接口，如果还是是创建中，那么显示loading。请求10次。10次之后弹出错误信息，提示联系客服。

3. 如果orderError==1 表示支付失败。弹出联系客服的窗口。
