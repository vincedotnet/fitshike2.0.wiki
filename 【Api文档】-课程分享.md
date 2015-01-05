# 1.课程分享页 API #
## 1.1 course.share 页面 ##


### 请求url： ###

`/course/share`

### 传参： ###
```
{
    playId : '' //本次播放记录ID，参看course.play
}
```

### 返回值： ###
```
course : { 
  courseBrief{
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
     status:'',   // played=已经练过的课； active=激活的课程； booked=预订的课程
     coach:{ //全部可选
         id:'', //教练Id。
         userBrief:{ }  //用户数据block
         intro:'', //教练一句话简介
     }
  },
  calorie:'',   // 卡路里
  startTime:'',//课程播放时间
  targets:{ //挑战数据 （可能为空）
    'pushups60s':{ 
      'value':'', // 俯卧撑 挑战的次数
    },
    'crunch60s':{
      'value':'', // 仰卧起坐 挑战次数
    }
    ...  
  },
  userBrief : { //
    id:'', //用户id
    name:'', //用户名
    isAnon:'',//是否匿名用户
    avatarUrl：'' //用户头像
  }
}
playId:'' //回传本次播放记录ID，参看course.play


```
