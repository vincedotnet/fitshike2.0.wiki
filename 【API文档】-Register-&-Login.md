# 1.注册API #
## 1.1 验证邮箱唯一性 ##

### 请求url： ###

`/auth/emailuniq`

### 传参： ###
```
ANY {email:''}
```

### 返回值： ###
```
result = int
  0:是唯一
  1:不是唯一 （提示用户邮箱已被注册）
```

## 1.2 验证用户名唯一性 ##
### 请求url： ###
`/auth/nameuniq`

### 传参： ###
```
ANY {name:''}
```

### 返回值： ###
```
result = int
  0:是唯一
  1:不是唯一 （提示用户名已被注册）
```

## 1.3 register.do 注册提交 ##
### 请求url： ###
`/register/do`

### 特殊说明： ###
```
****字段的格式有效性，错误提示，全部由web前端或app验证
****先验证合法性，不合规则的数据，不提交服务器请求，数据合法再验证唯一性
****邮箱，用户名的有效性在离开焦点时验证

密码规则 6-30位，大小写中英文，数字，常见字符
用户名规则 2-20位 中英文或任意非空白字符(中文等unicode字符算一位)

密码正则   /^[a-zA-Z0-9`~!@#$%^&*()_+-=<>.]{6,30}$/
用户名正则(2-20非空白字符)    /^\w{2,20}$/   
邮箱正则   /^([a-zA-Z0-9_\.\-])+\@(([a-zA-Z0-9\-])+\.)+([a-zA-Z0-9]{2,4})+$/
```

### 传参： ###
```
POST  {
  email:'', 
  name:'', 
  pwd:'****', 
  year:出生年份,  
  gender:''性别,
  weight:int 体重,
  anonId:'' //如果之前是匿名用户，现在转正，就传。
}
```

### 返回值： ###
```
result = int: 0是成功； 1是email不唯一； 2是name不唯一
```

### 返回处理： ###
```
result=0(成功)的情况下,使用输入的email和密码ajax请求“上传登录表单”的api。
```



# 2.登录API #
## 2.1 login.do 上传登录表单 ##

### 请求url： ###

`/login/do`

### 传参： ###
```
POST {
  email:'',  //如果是匿名账号登陆，不传。其它如第三方登录也不传。
  pwd:'',  //如果是使用authToken登录就不需要传pwd。其它如第三方登录也不传。
  authToken: 
  anonId:''  //如果是匿名账号登陆，就传
  mtk:''  //本地有这个就用这个登录，email,pwd,authToken,anonId这些无关的参数就不要传了
  isWap: //=1表明是wap
  goto: //='false'表明禁止服务器控制登录后跳转
  openAuth: //如果是第三方登录，就上传这个(email,pwd,authToken,anonId这些无关的参数就不要传了)，数据格式为数组。
              比如微信登录就上传openAuth[type]='weixin', openAuth[code]=xxx
}
```

### 返回值： ###
```
result : 参看下面的“返回处理”   
mtk : (可选)。如果有这个返回，就保存在本地，以后都用这个登录。
userBrief : {
  id : '', //用户ID
  name : '', //用户name
  avatarUrl : '', //空字符串或者用户头像url
  phone:'' //手机号码字符串（带*号）。如果是空串，则表明未保存过手机号码。
  isAnon: boolean, //true表示这是个匿名用户
  account:{
     status:'' //用户一卡通权限的状态值：active=激活中，frozen=冻结，expired=过期， empty=无权限
     onTrial:boolean //=true的时候“一卡通”要改成“试用”
     expire:'' //用户一卡通权限的过期时间显示字符串，如果状态不是active就不应该使用这个值
  }
}
```

### 返回处理： ###
```
 result=0为登录成功。
 result=10是authToken或mtk、pwd这些出错、客户端必须销毁它们并重新登录(但如果用户是匿名账号，就不能销毁，只跳转至登录窗口)
```

## 2.2 logout 登出 ##

### 请求url： ###

`/logout`

### 传参： ###
```
无
```

### 返回值： ###
```
result :(可选)。 有此值且等于0为成功
```

### 返回处理： ###
```
无
```

# 3.匿名相关API #
## 3.1 register.anon.do 进行匿名注册 ##

### 请求url： ###

`/register/doanon`

### 传参： ###
```
POST {
  anonId:'' //匿名ID：随机生成一个32位UUID
  pwd:'' //密码=md5(存在客户端的匿名密钥 + anonId)
  anonUniq:'' //如果可以的话，传一个用户也能查到的手机的唯一标识, 作为将来数据丢失寻回的一个参照码。
}
```

### 返回值： ###
```
result = int: 0是成功
```

### 返回处理： ###
成功的话，请求login.do接口来登录。登录也成功的话就应该把anonId和pwd保存下来，以便下次作为用户存在的判断和登录使用。

## 3.2 register.fromanon 匿名账号转正注册的表单 ##

### 请求url： ###

`/register/fromanon`

### 传参： ###
```
ANY{
  anonId:'' //匿名ID
}
```

### 返回值： ###
```
gender:'' //性别， 非空字符串就预输入到注册表单上
year:int  //年龄， 非0数字就预输入到注册表单上
```

### 返回处理： ###
按普通用户的注册流程走

# 4.扫码登录 #

## 4.1 auth.uuid.set 扫码设置uuid ##

### 请求url： ###

`/auth/uuid/set`

### 传参： ###
```
uuid : 一个客户端生成的uuid+一定长度的随机字符串
```

### 返回值： ###
```
 无
```

## 4.2 auth.token.get 使用uuid获取用户token ##

### 请求url： ###

`/auth/token/get`

### 传参： ###
```
uuid : 之前生成的uuid
```

### 返回值： ###
```
result:int //0为成功。1为继续轮询（必须每3秒才请求一次并且有个超时关闭二维码）
authToken:str //成功才返回。用来登录的token，记录在本地每次打开app拿来登录
email:str //成功才返回。用来登录的email，记录在本地
```