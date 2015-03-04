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
	  userBrief:{}, //block, 参照user.home
	  province:'', //所在省
	  city:'', //所在城市
	  area:'', //所在区域
	  location:'', //详细地址
	  coverSmall:'', //封面小图的相对地址
	  desc:'', //简介
	  phone:'', //联系电话
	  weight:'', //权重
	  status:'', //状态
      courseClassification:[], //健身房的课程分类，为数组,结构['yoga'=>1,'plati'=>1,...]
	  longitude:'', //经度
	  latitude:'', //纬度
}
```

```
{  // BLOCK gymDetail extends BLOCK gymBrief
  coverBig:'', //封面大图的相对地址
  to:'', //乘车路线
  bulletin:'', //最新公告
  courseIntro:'', //课程介绍
  detailDesc:'', //详细描述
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