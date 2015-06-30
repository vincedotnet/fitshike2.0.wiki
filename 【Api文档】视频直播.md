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
playingEntry : {
        id : str ,//直播id
        startTime : int ,//直播开始时间戳
        courseId : str , //直播视频id
        type : str,// live 是直播，recorded 是录播
        ended : boolean ,//直播是否已经结束。
        endTime : int ,//直播结束时间
        courseDetail : {Block CourseDetail},
    } ,
playingTime : int ,//视频播放时间
nextEntry : {
        id : str ,//直播id
        startTime : int ,//直播开始时间戳
        courseId : str , //直播视频id
        type : str,// live 是直播，recorded 是录播
        ended : boolean ,//直播是否已经结束。
        endTime : int ,//直播结束时间
        courseDetail : {Block CourseDetail},
    },
waitingTime : int ,//下次视频的等待时间
playSource : {
        envent:[],
        videoUrl : str，
        playId : str，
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
calendar:{
    '20150630':[
            0 =>{//参照live/index中的playingEntry},
            ...
        ],
    '20150701':[],
    '20150702':[],
    '20150703':[],
    '20150704':[],
    '20150705':[],
    '20150706':[],
}
```

### 返回处理： ###

```
无
```
