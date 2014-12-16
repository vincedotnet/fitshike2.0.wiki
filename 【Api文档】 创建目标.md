# 1.创建目标API #
## 1.1 intent.choose  选择目标 ##

### 请求url： ###

`/intent/choose`

### 传参： ###
```
无
```

### 返回值： ###
```
intents : [ //目标列表
  {
    id:'', 
    title:'',  
    coverSmallUrl:'', //封面小图
  },
  ...
]

lastTargets : { //最新的身体数据（target），可能为空，如果有则预输入到表单上，（且直接跳到第二步？）
  'height':{'value':'173'}, //凡是身体数据的值，就当是字符串，直接粘贴到表单上即可
  'weight':{'value':'67'},
  ...
}

gender : ''(可选)。男=male， 女=female。 如果值不为空则预输入到表单上，且禁止用户再选；如果没有，默认male

activeRecord : { //false or object. 如果当前有未关闭的目标，返回该目标记录的数据。否则返回FALSE。
                 //返回的object数据参见intent.lists里面的每一个对象的格式。
                 //注意根据不同状态值（这里不会返回40的状态值）的不同交互
  ...
}
```

## 1.2 intent.setup  保存目标 ##

### 请求url： ###

`/intent/setup`

### 传参： ###
```
{
  'id':'', 目标id
  'targets': 身体数据数组 表单的name分别是targets[height], targets[weight] 这样的格式，空的不传。
  'gender':  只有第一次才传。
}
```

### 返回值： ###
```
recordId:新创建成功的目标记录ID
```

### 返回处理： ###
```
无
```