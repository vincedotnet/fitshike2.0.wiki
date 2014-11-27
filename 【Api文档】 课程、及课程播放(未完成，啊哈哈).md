# 1.课程详细页 API #
## 1.1 course.view 页面 ##

### 特殊说明！ ###
client端每两个小时刷新一次页面

### 请求url： ###

`/course/view`

### 传参： ###
```
{id:课程id}
```

### 返回值： ###
```
course = { //课程信息，其它默认的数据返回可参见user.home Api。
  ...
  status:'',   // locked=不可播放的课程； active=可播放的课程
}
birthType = false or str //起源类型，如果非false，则需要在开始or继续播放的API中回传server
birthId = false or str //起源ID，如果非false，则需要在开始or继续播放的API中回传server
x = false or str //播放时间点，如果非false，则需要在开始or继续播放的API中回传server
continueTime = false or str //续播的锚点秒数。如果非false，则可以续播，并且续播从此秒数开始。 
```

# 2.课程播放 API #
## 2.1 course.play 开始或者继续播放 ##

### 请求url： ###

`/course/play`

### 传参： ###
```
{
  id:课程id， 
  birthType:参见course.view说明, 
  birthId:参见course.view说明, 
  x:参见course.view说明, 
  type:'start'=从头开始播放； 'continue'=继续上次进度播放
}
```

### 返回值： ###
```
events= { //课程交互信息。后续补充
 ...
}
videoUrl= '' //视频相对地址
playId = '' //本次播放记录ID，在course.playing中回传
```