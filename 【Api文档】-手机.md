## 1.1 生成验证码 ##

### 请求url： ###

`/phone/captcha/make`

### 传参： ###
```
phone //如果不是纯数字就不要传过来了
```

### 返回值： ###
```
status: false or {BLOCK=packageBrief} //有可升级包的时候返回packageBrief，否则返回false

waitLeft: false or {BLOCK=packageBrief} //有可升级包的时候返回packageBrief，否则返回false
```