# 1.课程详细页 API #
## 1.0 course.lists 课程库 ##

### 请求url： ###

`/course/lists`

### 传参： ###
```
num:int //获取的数量
```

### 返回值： ###
```
courses : [
  {Block coursTiny},
  ...
]
```

## 1.1 course.view 页面 ##

### 特殊说明！ ###
client端每两个小时刷新一次页面

### 请求url： ###

`/course/view`

### 传参： ###
```
id:课程id
birthType:(可选)。指定播放原因的时候需要用到
stageId:（可选）。如果是训练计划点进来的就要传birthType和stageId
```

### 返回值： ###
```
flowFlags : { 
  promptWeight:boolean //true表示需要建议用户填体重
  promptGender:boolean  //true表示需要建议用户填性别
  promptYear:boolean  //true表示需要建议用户填出生年份
}
course : { //课程信息，其它默认的数据返回可参见user.home Api。
  ...
  status:'',   // locked=不可播放的课程； active=可播放的课程
}
commentBirthType : '' //参看评论Api文档，此值作为'birthType', course里面的id作为'birthId'，即可使用评论Api
birthType = false or str //起源类型，如果非false，则需要在开始or继续播放的API中回传server
birthId = false or str //起源ID，如果非false，则需要在开始or继续播放的API中回传server
x = false or str //播放时间点，如果非false，则需要在开始or继续播放的API中回传server
continueTime = false or str //续播的锚点秒数。如果非false，则可以续播，并且续播从此秒数开始。 
visitors :{//播放课程的总数，还有播放过课程的用户列表
    visitorNum:int,//课程播放次数
    userList:[//播放过课程的用户列表
        0=>Block userTiny,
        ...
    ],
},
```

# 2.课程播放 API #
## 2.1 course.play 开始or继续播放or重播 ##

### 特殊说明！ ###
如果用户在client端播放过程中暂停了播放，但没有退出进入播放的那个页面（user.home或者course.view等），这个时候用户再点击“开始播放”或者“继续播放”都不应该再请求服务器端，直接client端触发播放。但如果用户刷新了(user.home或者course.view等)，就得重新全按server Api走。（注意！这里的逻辑和"重播"是没有关系的）

### 请求url： ###

`/course/play`

### 传参： ###
```
{
  id:课程id， 
  birthType:参见course.view说明, 
  birthId:参见course.view说明, 
  x:参见course.view说明, 
  type:'preview'=预览; 'start'=从头开始播放； 'continue'=继续上次进度播放； 'replay'=重播
  replayId:把server之前返回的replayId传给server，同时type必须=='replay'
}
```

### 返回值： ###
```
events: { //课程交互信息。里面各类型都是可选为空的。
 'audio' : [ //音频类。 里面都是按startTime排序的数组，其它类型也是。
    { 
      'startTime' : int, //开始时间，秒数
      'audio' : '', //音频文件的相对url
    },
    ...
  ]
 'notice' : [{ //提示类
    'startTime' : int, 
    'duration' : int, //持续时间
    'subTitle' : '', //提示内容
  }, ...]
 'process' : [{ //进度条
    'startTime' : int, 
    'duration' : int, 
    'title' : '', //一级标题
    'subTitle' : '', //二级标题
    'style' : int, //样式（颜色），1 or 2
  }, ...]
 'counter' : [{ //指标数据输入。 上传接口参看2.3 course.play.target
    'startTime' : int, 
    'duration' : int, 
    'metric' : '', //指标key，具体常量定义参看“【全局常量】指标数据”
    'title' : '', //指标标题
    'value' : '',//挑战完成次数。重播或者暂停，并填写过挑战次数之后才会有返回。
  }, ...]
}
videoUrl: '' //视频相对地址
videoLowUrl: ''//低清视频相对地址
videoUrlList:{
    oss:{
        'high':'',//高清视频播放地址（相对地址）
        'low':'',//低清视频播放地址（相对地址）
    },
    qiniu:{
        'high':{
            'bandwidth':int,//带宽
            'url':'',//高清视频播放m3u8下载地址（绝对地址）
        },
        'low':{
            'bandwidth':int,//带宽
            'url':'',//低清视频播放m3u8下载地址（绝对地址）
        }
    }
}
playId : '' //本次播放记录ID，在course.playing中回传。如果播放类型是'preview'，则这里返回的是空字符串
courseType: '' //视频的类型：normal test relax  , 其中test和relax类型视频播放中不出现难易选择
```

## 2.2 course.playing  播放中心跳 ##

### 特殊说明！ ###
一，本接口主要作用是通知server当前的播放进度。为了防止在大规模同时段播放时候的服务器阻塞，client端应该按随机间隔发送心跳，例如：随机10-30秒间发送一次，如此循环。 但是播放到最后一秒必须马上发送一次心跳（此时上传的played秒数应该===视频的总时长）。

### 请求url： ###

`/course/playing`

### 传参： ###
```
{
  playId:参见course.play说明,
  played:当前播放进度的秒数, 
  cpt:当前这一次打开后（不管是新播放还是继续播放），从0开始累计播放过的秒数，每发一次playing请求之后也清0。最少传1。
  type:如果本次播放是属于“重播”，必须type=='replay'
}
```

### 返回值： ###
```
calorieBurn :int 燃烧的卡路里数
如果播放中途出了 code!=0\网络连接\ 等任何问题的话，应该显示个图标警告用户可以重连什么的
audiencesTotal:int //观众总数
audiences:[  //观众列表
  {Block userTiny},
  ...
]
```

## 2.3 course.play.target 播放中上传指标数据 ##

### 请求url： ###

`/course/play/target`

### 传参： ###
```
playId:参见course.play说明
targets:格式和上传身体数据一样，比如targets[pushups60s]=10
```

### 返回值： ###
```
无
如果播放中途出了 code!=0\网络连接\ 等任何问题的话，应该显示个图标警告用户可以重连什么的
```

## 2.4 course.play.conclude 播放中反馈难易 ##

### 特殊说明！ ###
“重播”中不能调用本接口！！

### 请求url： ###

`/course/play/conclude`

### 传参： ###
```
playId:参见course.play说明
played:参见course.playing说明
isHard:难=1，易=0 注意！到了选择难易结束时间但用户还不选，则自动请求该接口且“不传此值”！
```

### 返回值： ###
```
无
如果播放中途出了 code!=0\网络连接\ 等任何问题的话，应该显示个图标警告用户可以重连什么的
```