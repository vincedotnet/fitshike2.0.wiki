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

