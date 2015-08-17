## 1.1 获得去过的人##
### 请求url： ###

`/footprint/get`

### 传参： ###
```
{
  birthType:'', 
  birthId:'', 
  page:请求的页数
}
```

### 返回值： ###
```
totalNum : int ,//去过的人数（为假数据）
userLists : [Block UserTiny,...... ],//去过的人列表（最多200人）
totalPage ： 总数据的页数。
```

### 返回处理： ###

最多只让显示200条数据。
