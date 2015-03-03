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