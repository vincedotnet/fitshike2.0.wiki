# 1, 热点推荐 #
## 1.1 topic.hot 推荐热点列表##

### 请求url： ###

`/topic/hot`

### 传参： ###
```
page:int //返回的页数
```

### 返回值： ###
```
hot: 
[
    {extends BLOCK timelineBrief
    },
    ...
]，
totalPage : int ,//总的页数

### 返回处理： ###

无