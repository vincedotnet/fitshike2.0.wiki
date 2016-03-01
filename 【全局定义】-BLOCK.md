```
{  // BLOCK intentBrief
    id:str  //训练计划id
    title:str  //训练名称  
    coverSmallUrl:str  //封面小图相对地址
    coverSmall2Url:str  //封面小图2相对地址
    preview:str  //10秒钟预览视频地址（绝对地址）
    intro:str  //训练计划一句话简介
    days:int  //训练总天数
}
```

```
{  // BLOCK intentDetail extends BLOCK intentBrief
   detail:str  //详细描述
   coverBigUrl:str  //封面大图相对地址
   bgHugeUrl:str  //背景巨图相对地址
}
```

```
{  // BLOCK recordBrief
	sourceIntent ：{Block intentBrief}

    id:'',//目标记录的ID
    start:'', //训练计划开始时间
    end:'', //训练计划结束时间
    passedNum:int, //完成训练的次数
    percent:int, //完成训练的百分比
    totalCalorie, //总计燃烧的卡路里
    status : '' //状态码，10代表选择了训练计划，但是没有参与任何课程，20代表正在进行还有课程没训练完，30代表完成课程但是没有提交after,40代表完成并且提交了after
}
```

```
{  // BLOCK packageBrief
  verCode : int //包的version code 
  verName : str //包的version name 
  verForce : int //向下兼容的最低版本(version code) 
  url : str //包的下载地址 
  updateTitle : str //升级提示标题 
  updateDesc : [] //升级提示描述, 数组的一个元素代表描述的一行 
}
```

```
{  // BLOCK gymBrief
      id:'', 
      name:'', //健身房名字
      type:'', //健身房类型，健身房or工作室or其他
	  province:'', //所在省
	  city:'', //所在城市
	  searchCityId:'', //用于查询的城市Id，如果是直辖市 就是省id
	  area:'', //所在区域
      areaId:'', //所在区域id
	  location:'', //详细地址
	  coverSmall:'', //封面小图的相对地址
	  desc:'', //简介
	  phone:'', //联系电话
	  weight:'', //权重
	  status:'', //状态
      courseClassification:{}, //健身房的课程分类，为对象,结构{'yoga'=>'瑜伽','plati'=>'普拉提',...}
	  longitude:'', //经度
	  latitude:'', //纬度
          likedNum:int, //被赞总次数
          visitorNum:int, //去过健身房的人次                         
}
```

```
{  // BLOCK gymDetail extends BLOCK gymBrief
  coverBig:'', //封面大图的相对地址
  to:'', //乘车路线
  bulletin:'', //最新公告
  courseDetail:'', //课程表(依据模板来生成。为html)
  detailDesc:'', //详细描述（依据模板来生成。为html）
  coachIntro:'', //教练介绍
}
```


```
{  // BLOCK gymOrderBrief
  userBrief:{} //block, 参照user.home
  status:'' //newly=可使用状态，  consumed=已消费。
  gymBrief:{} //（可选，status=consumed下才有）block, 参照BLOCK gymBrief
  isNew:boolean //该消费码是否是第一次生成
  newlyTime:int //生成时间
  expiredStr:'' //过期时间文字，给前端用来组装提示信息。 比如'2015/03/03 24:00:00'
  consumedTime:int //消费时间
}
```

```
{  // BLOCK courseTiny
    id:'',
    isRest: //当天是否休息
    title:'',   
    level:'',  //难易度标识      
    bigGoal:'',     //课程分类标识
    bigGoalName:'',     //课程分类名称
    duration:'', 视频时长，秒为单位
    coverSmallUrl:'',  //封面小图的相对路径， /source/image/course/coverSmall/jp5469933de7377.jpeg
    type:'', //类型.  normal=普通， test=体侧， relax=拉伸。
    visitorNum:int,//播放次数,
    version:int,//课程版本
}
```  

```
{  // BLOCK courseBrief
    id:'',
    isRest: //当天是否休息
    title:'',   
    level:'',  //难易度标识      
    levelName:'',  //难易度名称   
    instruments:{'taban':'踏板', ...}, //器械列表： 标识=》名称    
    goals:{'keeping':'保持状态', ...},     //目标列表： 标识=》名称
    bigGoal:'',     //课程分类标识
    bigGoalName:'',     //课程分类名称
    coverSmallUrl:'',  //封面小图的相对路径， /source/image/course/coverSmall/jp5469933de7377.jpeg
    coverBigUrl:'',  //封面大图的相对路径， /source/image/course/coverBig/jp5469933de7377.jpeg
    coverShareUrl:'',//微信分享用小图的相对地址
    place:'',  //场地标识 
    placeName:'',  //场地名称 
    duration:'', 视频时长，秒为单位
    version:int,//课程版本
    status:'',   // played=已经练过的课； active=激活的课程； booked=预订的课程
    type:'', //类型.  normal=普通， test=体侧， relax=拉伸。
    coach:{ //全部可选
        id:'', //教练Id。
        userBrief:{ }  //用户数据block
        intro:'', //教练一句话简介
        type:'', //教练类型： normal | cloud
    }
}

```
```
{  // BLOCK courseWithPlayDetail
    playId:str,
    courseBrief:{Block courseBrief},
    userBrief:{Block userBrief},
    calorie:int, //卡路里
    targets:[],//挑战数据
    startTime:str,//课程开始时间
}

```

```
{  // BLOCK schItemBrief
  courseTiny:{} //block courseTiny
  stageId:str  //训练计划的关卡ID
  played:int  //=0未完成；=1完成过
  date:int  //日期
  isToday:bloolean  //是否今天的课程
  weekCount:int  //第几周
  ext:{}
}
```

```
{  // BLOCK userTiny
  id:str  //用户id
  name:str  //名字
  avatarUrl:str  //头像相对url
}
```

```
{  // BLOCK userStatusBrief
  userTiny:{Block userTiny}
  playTimes:int //训练次数
  playDuration:int  //训练总时长（秒）
  playCalorie:int  //训练总热量
  calorieLv:{
    lv:int  //热量等级
    name:str  //等级名称
    pic:str  //等级图片相对地址
    percent:int  //升级进度百分比
  }
  isFollowed:boolean,//是不是已经关注
  ext:{}
}
```

```
{  // BLOCK wealthBrief
    id:str  //用户钱包id
    coinOrig:int  //钱包余额原始数据（分）  
    coin:str  //钱包余额(元)
    pendingCoinOrig:int  //被冻结余额原始数据（分）  
    pendingCoin:str  //被冻结余额(元)
}
```

```
{  // BLOCK timelineBrief
  id:str, //时间线id
  ct:int ,//时间线发布时间戳
  userTiny:{extends BLOCK userTiny} ,//发布用户简略信息
  birthType:str,
  birthId:str, //和birthType一起，用于评论时间线。
  type:str, //时间线类型。现在有四种。{user:'用户手动发送的时间线',intentend:'训练计划结束',intentrecord;'开始新的训练计划',intentendcourse:'结束训练计划课程'}
  content:[
      text:str,//时间线的文字内容，可能为空。
      photos:[ //图片数组，都会返回，但只有一级评论才需要处理。
        {  //small是略缩图地址，big是大图地址，只有点击略缩图后才应该download大图
           'small'=>str, 
           'big'=>str
         },   
        ...
      ],
      attach:{},//附加数据（如果非用户(type=='user')触发的时间线就会有附加数据。）
  ], 
  likedNum:int, //点赞的用户数目
  isLiked:boolean, //是否点赞了。用于控制心的显示
  likedUser:[//点赞用户列表
      {
          extends BLOCK userTiny
      }
      ...
  ],
  commentSnapshot：{
    infoTotal:int  //评论总数
    lastUserId:str  //最近一条评论的用户ID
    lastUserName:str  //最近一条评论的用户名
    lastContent:str  //最近一条评论的内容
  }
  ext:{}
}
```

```
{  // BLOCK finalPriceBrief
    useCoupon:boolean  //是否使用了优惠码
    couponWrong:boolean  //=true表示上传了优惠码但是是错的
    couponReduce:str  //优惠码优惠了多少价格  
    useWallet:boolean  //是否使用了钱包余额
    walletCoin:str  //使用了多少钱包余额
    walletReduce:str  //钱包余额优惠了多少价格
    finalPrice:str  //最终价格
}
```

```
{  // BLOCK walletRecord
    id:str  //record id
    tradeTime:str  //时间戳
    value:str  //余额正负值
    totalLeft:str  //剩余余额
    displayType:str  //显示类型（例：赠送）
    displayDetail:str  //显示详情（例：新用户注册）
}
```

```
{  // BLOCK adBrief
    id:str  //banner id
    title:str  //活动名称
    type:str  //值为app表示app内跳转，值为webview就是打开网页
    link:str  //外链网页，带http的绝对地址
    picture:str  //图片相对地址
    route:str  //app内跳转的约定
    params:[]//跳转需要的参数（通常对应api）是一个数组
}
```

```
{  // BLOCK liveDetail
    id : str ,//直播id
    startTime : int ,//直播开始时间戳
    courseId : str , //直播视频id
    dj : str,//视频主播
    type : str,// live 是直播，recorded 是录播
    ended : boolean ,//直播是否已经结束。
    endTime : int ,//直播结束时间
    courseDetail : {Block CourseDetail},
}
```

```
{  // BLOCK letterBrief
    id : str ,//邮件的id
    timestamp: int , //邮件创建的时间
    userTiny: Block userTiny, //邮件作者信息
    msg: str, //邮件内容
}
```

```
{  // BLOCK sessionBrief
    id : str ,//邮件会话的id
    inBlacklist : boolean,//是否在黑名单中
    createdTime : int , //邮件会话创建的时间
    toUserTiny : Block userTiny, //收件人的信息
    lastEntry : Block letterBrief, //最近一条邮件内容
    unread ：int ,// 会话未读的数量。
}
```


```
{  // BLOCK filmTiny
    id : str ,//小视频的id
    title: str,//小视频标题
    status: str, //状态
    cover: str, //封面的相对地址
    coverWithBtn: //封面的相对地址（有水印用于微信分享）
}
```


```
{  // BLOCK filmBrief
    id : str ,//小视频的id
    title: str,//小视频标题
    status: str, //状态
    cover: str, //封面的相对地址
    coverWithBtn:str, //封面的相对地址（有水印用于微信分享）
    source: str, //原始图地址
    expertBrief: Block expertBrief, //教练信息
    likedUsers :[userTiny,...], //点赞用户列表
}
```


```
{  // Block activityTiny
    id : str ,//活动id
    name: str,//活动标题
    intro: str, //活动一句话简介
    startTime: int, //活动开始时间
    endTime: int, //活动结束时间
    communityName: str, //小区名
    longitude: //经度
    latitude: //纬度
    coverSmallUrl: str, //小图url
    ended: boolean, //活动是否结束
    orderStatus: str, //用户的订单状态:'none'=没报名（或者用户没登录）; 'newly'=已经报名; 'consumed'=已经核销（签到）
}
```

```
{  // Block activityBrief extends BLOCK activityTiny

    coverBigUrl: str, //大图url
}
```

```
{  // Block activityUser
    id: str ,//用户id
    phone: str ,//最近一次输入的手机号码
    name: str,//最近一次输入的姓名
}
```

```
{  // Block activityOrderDetail
    id: str ,//订单id
    activityBrief: {Block: activityBrief}
    token: str, //生成二维码用的token
}
```

```
{  // BLOCK somatotypeBrief
    id:str  //体型id
    title:str //体型名称
    order:int //显示顺序
    coverSmallUrl:str //体型未选中时候的图片相对地址
    coverSmall2Url:str //体型选中后的图片相对地址
    intro:str //体型介绍

}
```

```
{  // BLOCK courseWithScheduleDetail
    playId:str  //阶段视频播放的id
    isEnded:boolean//视频是否播放完成
    courseBrief//参照 courseBrief
    userBrief//参照userBrief
    targets// 课后训练的数据。

}
```