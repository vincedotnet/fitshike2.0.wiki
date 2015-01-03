# 1.user API #
## 1.1 user.set 用户设置页面 ##


### 请求url： ###

`/user/set`

### 传参： ###
```
上传头像key：avatar，  如果是用base64形式需要添加后缀，参看上传照片的规则。
```

### 返回值： ###
```
无
```

## 1.2 user.setfor.calorie 提交计算卡路里所需的信息 ##


### 请求url： ###

`/user/setfor/calorie`

### 传参： ###
```
recordId:  //可选（当有targets提交的时候，必须提交这个ID）。intentRecord id， 目标记录ID
targets: //可选。和其它提交身体数据的方式相同，如提交体重：targets[weight]=120
gender: //可选。性别
year: //可选。出生年份

```

### 返回值： ###
```
无
```


## 1.3 auth.pwd.store 设置密码 ##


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