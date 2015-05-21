# 1, 体型数据测量 #
## 1.1 测量数据列表##
### 请求url： ###

`/physical/lists`

### 传参： ###
```
无
```


### 返回值： ###
```
list:arr,//记录数组，['recordId']为记录id,['date'],添加的时间，为时间戳。
hasMade:boolean, //是否添加过体侧数据，为false说明没有添加过。
canCreate:boolean, //是否可以添加体侧数据。如果可以就显示添加按钮。
```

### 返回处理： ###

无

## 1.2 添加测量数据##
### 请求url： ###

`/physical/add`

### 传参： ###
```
targets:身体数据数组 表单的name分别是targets[height], targets[weight] 这样的格式
photo:照片
```

### 参数说明： ###
```
目前需要上传的数据，以及大小范围
targets[height], //身高(cm) 80-260
targets[weight]，//体重(kg) 20-350
targets[neckcircum], //颈围(cm)10-80
targets[forerarmcircum], //前臂围(cm) 10-80
targets[upperarmcircum], //上臂围(cm) 3-100
targets[bustline], //胸围(cm) 20-260
targets[waistline],//腰围(cm) 10-200
targets[hipline],//臀围(cm) 10-260
targets[thighcircum],//大腿围(cm) 5-160
targets[shankcircum],//小腿围(cm) 1-100
targets[zuozijinglilashen],//坐姿静力拉伸(cm) -50~50
targets[pushups60s],//一分钟仰卧起坐 1-220
targets[crunch60s]，//一分钟俯卧撑 1-420

身体指数的计算公式
BMI = 体重（kg）/身高^2(m)
WHR = 腰围（cm）/臀围（cm）

```

### 返回值： ###
```
recordId:str
userBrief:{Block UserBrief}

```

### 返回处理： ###

无
## 1.3 查看测量数据##
### 请求url： ###

`/physical/view`

### 传参： ###
```
recordId:记录的id
```


### 返回值： ###
```
record:{
    id:str,//记录id
    targets:{//用户的身体数据。  
      'height':{'value':'173'}, 
      'weight':{'value':'67'},
      ...
    },
    photoUrl:str,//相片的相对地址
}
userBrief:{Block UserBrief}

```

### 返回处理： ###

无
## 1.4 编辑测量数据##
### 请求url： ###

`/physical/edit`

### 传参： ###
```
recordId:记录的id
targets:身体数据数组 表单的name分别是targets[height], targets[weight] 这样的格式
photo:照片
```

### 参数说明： ###
```
参照 `/physical/add`

```

### 返回值： ###
```
userBrief:{Block UserBrief}

```

### 返回处理： ###

无
## 1.5 删除测量数据##
### 请求url： ###

`/physical/delete`

### 传参： ###
```
recordId:记录的id
```


### 返回值： ###
```
无

```

### 返回处理： ###

无