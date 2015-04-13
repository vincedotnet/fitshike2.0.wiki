# intent.view , intent.lists api 页面#
## 1.1 intent.view 页面##

### 请求url： ###

`/intent/view`

### 传参： ###
```
{id : 'intentId'}
```

### 返回值： ###
```
intentDetail : 
  {
    id:'', 
    title:'',  
    coverSmallUrl:'', //封面小图
    preview:'', //10秒钟预览视频（绝对地址）
    detail:'', //图文简介
    coverBigUrl:'' //封面大图
  }

birthType : '', //请求comment
birthId : '', //请求comment
```

## 1.2 intent.lists 页面##

### 请求url： ###

`/intent/lists`

### 传参： ###
```
无
```

### 返回值： ###
```
intents : [ //目标记录列表，按照时间降序排列
  {Block recordBrief},
  ...
]
```

### 返回处理： ###
```
无
```

## 1.3 intent.detail.article 页面  ##

### 请求url： ###

`/intent/detail/article`

### 传参： ###
```
{id:'目标id'}
```

### 返回值： ###
```
detail :  //详情

```


## 1.4 intent.schedule 页面  ##

### 请求url： ###

`/intent/schedule`

### 传参： ###
```
{id:'intentRecord id，用户训练计划记录ID'}
```

### 返回值： ###
```
recordBrief : {Block recordBrief}
schedule:  [
  {Block:schItemBrief},
  ...
]
birthType:str  //点击日历每个元素进入course.view的时候，把birthType和该schItemBrief的stageId也传过去。
```

## 1.5 intent.album 页面  ##

### 请求url： ###

`/intent/album`

### 传参： ###
```
{id:'intentSource id，训练计划ID'}
```

### 返回值： ###
```
intentBrief : {Block recordBrief}
courses:  [
  {Block courseTiny},
  ...
]
```