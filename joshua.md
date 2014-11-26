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

## 1.2 保存目标 ##

### 请求url： ###

`/intent/setup`

### 传参： ###
```
{
  'id':'', 目标id
  'targets': 身体数据数组 表单的name分别是targets[height], targets[weight] 这样的格式
}
```

### 返回值： ###
```
无
```
