## 1. 上传视频 ##

### 1.1 film.upload 接口 ###

### 接口说明 ###

在'APP' ==> '我' ==> '设置' 界面。依据userBrief 里面的 字段 isExpert 的值来显示按钮。

如果 isExpert 值为 'true' 那么就显示 '添加美拍视频' 的按钮。

### 请求url： ###

`/film/upload`

### 传参： ###
```
reference: str, //美拍分享网址
title : str , //绝招标题
desc : str //绝招说明
```

### 返回值： ###
```
id : str // 上传视频的id
```

### 返回处理： ###

依据返回的 'id' 来请求 '/film/status' 接口。

请求规则： 
如果请求返回的'filmTiny' 中 'status'字段的值不是 'active' 那么继续显示loading，2秒后再次请求接口。依次循环5次直到值为active。如果依然不行。就显示网络出错，重新操作。

### 1.2 film.status 接口 ###

### 请求url： ###

`/film/status`

### 传参： ###
```
id : str //视频的id
```

### 返回值： ###
```
filmTiny
```

### 返回处理： ###

如果返回字段'status'的值为'active' 那么取返回数据中的图像等信息用于微信分享。

分享的网址的拼接方式为

{域名}/film/view?id={id}

### 1.3 film.view 接口 ###

### 请求url： ###

`/film/view`

### 传参： ###
```
id : str //视频的id
```

### 返回值： ###
```
filmBrief
```

### 返回处理： ###

无





