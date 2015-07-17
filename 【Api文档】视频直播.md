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
audio: str ,//rtmp音频直播地址。
status : str ,//直播状态,可能为 playing,waiting,ending
chartroomId : str, //直播间的id ,也是entry的id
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

如果`status=playing` 那么说明有课程正在直播，课程的播放数据从`playingEntry`,`playSources`中取，播放时间点为`playingTime`。音频直播的url为`audio` 。就是用户点击播放后，课程进度跳到playingTime的位置，并且马上发一次course.playing请求。聊天室的idchartroomId。

如果`status=waiting` 那么说明无正在直播课程，下节可播放数据从`nextEntry`中取，等待时间为`waitingTime`

如果`status=ending` 那么说明无正在直播课程，也没有下节可以播放课程。

如果有视频直播，但是`chartroomId`为空，则说明聊天室创建失败。此时要关闭聊天功能。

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
    0=>{
      date:str, //日历日期
      hasLive:boolean,//是否有课程
      entry:[0=>Block liveDetail,...],//直播课程数据。
    },
    1=>{},
    2=>{},
    3=>{},
    4=>{},
    5=>{},
    6=>{}
]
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