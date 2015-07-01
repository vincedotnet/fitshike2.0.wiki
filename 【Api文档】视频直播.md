## 1.1 直播首页##
### 请求url： ###

`/live/index`

### 传参： ###
```
无
```

### 返回值： ###
```
notice : str ,//直播公告
status : str ,//直播状态,可能为 playing,waiting,ending
playingEntry : {Block liveDetail} ,
playingTime : int ,//视频播放时间
nextEntry : {{Block liveDetail},
waitingTime : int ,//下次视频的等待时间
playSources : { //和course.play的返回相同，详细数据参看course.play接口
        envent:{},
        videoUrl : str，
        playId : str， //这里注意没登陆的时候返回的是空。没登陆的情况下不要请求course.playing
        courseType : normal,
    },
```

### 返回处理： ###

如果`status=playing` 那么说明有课程正在直播，课程的播放数据从`playingEntry`,`playSource`中取，播放时间点为`playingTime`

如果`status=waiting` 那么说明无正在直播课程，下节可播放数据从`nextEntry`中取，等待时间为`waitingTime`

如果`status=ending` 那么说明无正在直播课程，也没有下节可以播放课程。

## 1.1.1 直播日历##
### 请求url： ###

`/live/calendar`

### 传参： ###
```
无
```

### 返回值： ###
```
calendar:[
    0=>'20150630':[
            {Block liveDetail},
            ...
        ],
    1=>'20150701':[],
    2=>'20150702':[],
    3=>'20150703':[],
    4=>'20150704':[],
    5=>'20150705':[],
    6=>'20150706':[],
[
```

### 返回处理： ###

```
无
```

## 1.1.2 直播观众 ##
### 请求url： ###

`/live/audiences`

### 传参： ###
```
liveEntryId:
num:要获取的数目
```

### 返回值： ###
```
audiencesTotal:int //观众总数
audiences:[  //观众列表
  {Block userTiny},
  ...
]
```

### 返回处理： ###

```
1，进入首页的时候，队列请求本接口来获取观众
2，但在登录状态并全屏观看的时候，应该直接使用course.playing的返回来刷新观众列表。不要用本接口。
3，只有获取“更多”观众的时候，才请求本接口
```
