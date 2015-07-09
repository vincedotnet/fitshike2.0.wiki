## 1.1 获取toke ##
### 请求url： ###

`/chat/token/get`

### 传参： ###
```
无
```

### 返回值： ###
```
tokenData : {
  code: int //200就是成功，其它情况应该算失败
  token:
  userId:
}
```

### 返回处理： ###
把token存到本地，下次直接取本地token来连接聊天服务器即可，如果连接不返回成功，则重新请求本接口来获取token并存到本地