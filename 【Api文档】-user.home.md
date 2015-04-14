# 1.user.home API #
## 1.1 user.home 页面 ##

### 特殊说明！ ###
一，用户没有在进行播放视频等操作的话，client端每两个小时刷新一次页面

二，可以在此页面直接请求course.play接口来播放视频，需上传的参数需要结合课程Api文档

三，如果是在本页面直接播放视频的，播放完毕后要刷新本页面

### 请求url： ###

`/user/home`

### 传参： ###
```
无
```

### 返回值： ###
```
flowFlags : { //本页面有多种状态，显示哪种状态依据flowFlags的键值而定。
  noIntent:boolean, //(可选)。true表示没有任何目标，参见 web-home-nothing.png
  endPlay:boolean, //(可选)。true表示目标课程完成，参见 web-home-end-but-not-closed.png
  showBefore:boolean, //(可选)。true表示需要显示before大图标，参见 web-home-side.png
  showAfter:boolean, //(可选)。true表示需要显示after大图标，参见 web-home-side.png
  promptBefore, //(可选)。true表示需要显示“完善before”按钮
  promptWeight, //(可选)。true表示需要建议用户填体重
  promptGender, //(可选)。true表示需要建议用户填性别
  promptYear, //(可选)。true表示需要建议用户填出生年份
}

commentBirthType : '' //参看评论Api文档，此值作为'birthType', courses里面每节课的id作为'birthId'，即可使用评论Api
birthType : '' //作用参看课程Api的 course.view 部分
birthId : '' //false or str , 作用参看课程Api的 course.view 部分

courses : { //课程列表, 按日期顺序排序
  20141112:{
    id:'',
    title:'',   
    level:'',  //难易度标识      
    levelName:'',  //难易度名称   
    instruments:{'taban':'踏板', ...}, //器械列表： 标识=》名称    
    goals:{'keeping':'保持状态', ...},     //目标列表： 标识=》名称
    coverSmallUrl:'',  //封面小图的相对路径， /source/image/course/coverSmall/jp5469933de7377.jpeg
    coverBigUrl:'',  //封面大图的相对路径， /source/image/course/coverBig/jp5469933de7377.jpeg
    place:'',  //场地标识 
    placeName:'',  //场地名称 
    duration:'', 视频时长，秒为单位
    isToday:（可选）。布尔值。存在这个key且值为true的时候，这节课是今天的课。
    status:'',   // played=已经练过的课； active=激活的课程； booked=预订的课程
    isRework:'',  （可选）。布尔值。当status=booked的时候返回，为true表示本课是重复昨天的课程。
    continueTime:'', //(可选)。active状态下才有这个值，作用参看课程Api的 course.view 部分
    x:'', //(可选)。active状态下才有这个值，作用参看课程Api的 course.view 部分
    replayId:'', //(可选)。在status不等于'active'的情况下，有可能返回这个值。如果返回了，就表明可以“重播”，参看course.play接口
    coach:{ //全部可选
        id:'', //教练Id。
        userBrief:{ }  //用户数据block
        intro:'', //教练一句话简介
        type:'', //教练类型： normal | cloud
    }
  },
  ...
}

recordBrief: { //false or object. 如果flowFlags.noIntent有值且==true，返回FALSE。否则返回当前目标记录的数据。
                 //返回的object数据参见 Block recordBrief
  ...
}
```

## 1.2 新版(2.4)user.home 页面 ##

### 特殊说明！ ###
一，用户没有在进行播放视频等操作的话，client端每两个小时刷新一次页面

二，可以在此页面直接请求course.play接口来播放视频，需上传的参数需要结合课程Api文档

三，如果是在本页面直接播放视频的，播放完毕后要刷新本页面(刷新不好做的情况下，至少也要重新请求接口来更新状态)

### 请求url： ###

`/user/home`

### 传参： ###
```
stageId: //【新版】（可选）。指定训练计划的当前课程是哪节。
```

### 返回值： ###
```
flowFlags : { //本页面有多种状态，显示哪种状态依据flowFlags的键值而定。
  noIntent:boolean  //【新版】true表示没有任何目标
  promptWeight:boolean //【新版】true表示需要建议用户填体重
  promptGender:boolean  //【新版】true表示需要建议用户填性别
  promptYear:boolean  //【新版】true表示需要建议用户填出生年份
}

intents:[ //训练计划列表。当flowFlags.noIntent=true并且是移动端的时候才会返回
  {Block intentBrief},
  ...
]

commentBirthType : '' //参看评论Api文档，此值作为'birthType', courses里面每节课的id作为'birthId'，即可使用评论Api
birthType : '' //作用参看课程Api的 course.view 部分
birthId : '' //false or str , 作用参看课程Api的 course.view 部分

weekDays : ['20140413', '20140414', ...]  //flowFlags.noIntent=false时返回。本周的日期数组。
courses : [ //课程列表数组，按日期顺序排序 (凡是注明【新版】的属性值，要么是新增的，要么是改良过的)
  {
    date:int //【新版】日期
    stageId:str //【新版】训练计划关卡ID    
    played:int //【新版】=1为完成过；=0未完成过   

    id:'',
    title:'',   
    level:'',  //难易度标识      
    levelName:'',  //难易度名称   
    instruments:{'taban':'踏板', ...}, //器械列表： 标识=》名称    
    goals:{'keeping':'保持状态', ...},     //目标列表： 标识=》名称
    coverSmallUrl:'',  //封面小图的相对路径， /source/image/course/coverSmall/jp5469933de7377.jpeg
    coverBigUrl:'',  //封面大图的相对路径， /source/image/course/coverBig/jp5469933de7377.jpeg
    place:'',  //场地标识 
    placeName:'',  //场地名称 
    duration:'', 视频时长，秒为单位
    isToday:boolean //【新版】值为true的时候，这节课是今天的课。
    isCurrent:boolean //【新版】值为true的时候，这节课是当前的课。(比如传了stageId过来的情况)
    continueTime:false or str, //【新版】非false的时候起效，作用参看课程Api的 course.view 部分
    x:str,  //【新版】作用参看课程Api的 course.view 部分
    replayId:'', //【新版】如果此值不为空字符串，就表明可以“重播”，参看course.play接口
    coach:{ //全部可选
        id:'', //教练Id。
        userBrief:{ }  //用户数据block
        intro:'', //教练一句话简介
        type:'', //教练类型： normal | cloud
    }
  },
  ...
]

recordBrief: {Block recordBrief} //当flowFlags.noIntent为FALSE的时候返回此object。

userStatusBrief:{Block:userStatusBrief}
```