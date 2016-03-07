# 1.user API #
## 1.0 user.edit 用户设置页面 ##


### 请求url： ###

`/user/edit`

### 传参： ###
无

### 返回值： ###
```
userBrief: {Block userBrief}
wealthBrief: {Block wealthBrief}
phone: '' //（可选），不为空则预输入到表单上
canChangePwd :boolean  //是否可以修改密码 
```

## 1.1 user.set 用户设置上传 ##


### 请求url： ###

`/user/set`

### 传参： ###
```
上传头像key：avatar，  如果是用base64形式需要添加后缀，参看上传照片的规则。
phone: //可选。电话。前端校验一下格式
gender: //性别(可选) female,male
year: int //年龄(可选)
```

### 返回值： ###
```
{block userBrief}
```

## 1.2 user.setfor.calorie 提交计算卡路里所需的信息 ##


### 请求url： ###

`/user/setfor/calorie`

### 传参： ###
```
targets: //可选。和其它提交身体数据的方式相同，如提交体重：targets[weight]=120
gender: //可选。性别
year: //可选。出生年份

```

### 返回值： ###
```
无
```


## 1.3 auth.pwd.store 重置密码 ##


### 请求url： ###

`/auth/pwd/store`

### 传参： ###
```
pwd:  //旧密码
newPwd: //新密码。前端需要检查正则格式

```

### 返回值： ###
```
result:int  =0表明修改成功
```


## 1.4 auth.forgot 忘记密码(邮箱表单页面) ##


### 请求url： ###

`/auth/forgot`



## 1.5 auth.remind 忘记密码邮件发送 ##


### 请求url： ###

`/auth/remind`

### 传参： ###
```
email:  //用户邮箱

```

### 返回值： ###
```
无
```


## 1.6 auth.pwd.resetbytoken 重置密码表单（从忘记密码邮件点击过来） ##


### 请求url： ###

`/auth/pwd/resetbytoken`

### 传参： ###
```
pwdToken:  //重置密码token，此参数已经自动附带在邮件链接中

```

### 返回值： ###
```
pwdToken： //重置密码token，原样放在表单hidden域，随新密码上传
```

## 1.7 auth.pwd.storebytoken 重置密码（从忘记密码邮件点击过来） ##


### 请求url： ###

`/auth/pwd/storebytoken`

### 传参： ###
```
pwdToken:  //重置密码token
newPwd:  //新密码。前端需要检查正则格式

```

### 返回值： ###
```
result:int  =0表明修改成功
```

## 1.8 user.profile 用户个人资料##

### 请求url： ###

`/user/profile`

### 传参： ###
```
{
    userId:str //用户id ,可选。
}
```

### 返回值： ###
```
userStatusBrief:{Block userStatusBrief},
```

### 返回处理： ###

无


## 1.9 user.tiny 用户个人简短资料##

### 请求url： ###

`/user/tiny`

### 传参： ###
```
{
    userId:str //用户id ,可选。
}
```

### 返回值： ###
```
userTiny:{Block userTiny}
```

### 返回处理： ###

无

## 1.10 user.me “我”##

### 请求url： ###

`/user/me`

### 传参： ###
```
无
```

### 返回值： ###
```
userBrief:{Block userBrief}
userStatusBrief:{Block userStatusBrief}
canUpdate:boolean  //是否需要提示升级
versionUpdate:空数组 or {Block packageBrief}   //只有canUpdate为true的时候返回block
```

### 返回处理： ###
无

## 2.0 user.log.action 客户端上报日志##

### 请求url： ###

`/user/log/action`

### 传参： ###
```
{
    actionType:str 
    data:数组
}
这个接口是客户端上报通用接口，根据不同的情况上报不同的参数值即可：
1，播放明显卡顿上报：
    actionType=CLIENT_PLAYER_STUCK
    data={
      'courseId'=>str //课程id，一定要是courseId不是其它的id
      'carrier'=>str //网络运营商
      'cellular'=>str //网络类型，3g、4g或wifi等
    }

```

### 返回值： ###
```
无
```

### 返回处理： ###

无