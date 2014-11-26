# 1.创建目标API #
## 1.1 选择目标 ##

### 请求url： ###

`/intent/choose`

### 传参： ###
```
无
```

### 返回值： ###
```
intents = { //目标列表
  id:'', 
  title:'',  
  coverSmallUrl:'', //封面小图
}

lastTargets = { //最新的身体数据，可能为空，如果有则预输入到表单上
  'height':'173',
  'weight':'67',
  ...
}
```

