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
  sourceCourse{
    id:'', //课程id
    title:'',//课程标题
    coverSmallUrl:'',//课程小封面
    coverBigUrl:'', //课程封面
    level:'',//难度
    duration:'',//视频时长（秒数）
  },
  calorie:'',   // 卡路里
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
