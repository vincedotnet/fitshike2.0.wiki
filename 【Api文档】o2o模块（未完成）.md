# pages.gym , gym.view 页面#
## 1.1 pages.gym 页面##

### 请求url： ###

`/pages/pages`

### 传参： ###
```
无
```

### 返回值： ###
```
gymLists : 
  [
    {
      id:'', 
      name:'', //健身房名字
	  userBrief:'', //参照user.home
	  province:'', //所在省
	  city:'', //所在城市
	  area:'', //所在区域
	  location:'', //所在省
	  coverBig:'', //封面
	  desc:'', //简介
	  phone:'', //联系电话
	  weight:'', //权重
	  status:'', //状态
	  longitude:'', //经度
	  latitude:'', //纬度
    }
  ...
]

canOrder : '', //是否能下单
accountGymStatus : '', //
gymTimesMax : '', //
```

## 1.2 gym.view 页面##

### 请求url： ###

`/gym/view`

### 传参： ###
```
{gymId:''} //健身房id
```

### 返回值： ###
```
gymDetail : 
	{
	  id:'', 
	  name:'', //健身房名字
	  userBrief:'', //参照user.home
	  province:'', //所在省
	  city:'', //所在城市
	  area:'', //所在区域
	  location:'', //所在省
	  coverBig:'', //封面
	  desc:'', //简介
	  phone:'', //联系电话
	  weight:'', //权重
	  status:'', //状态
	  longitude:'', //经度
	  latitude:'', //纬度
	  to:'', //乘车路线
	  bulletin:'', //最新公告
	  courseIntro:'', //课程介绍
          detailDesc:'', //详细描述
	  coachIntro:'', //教练介绍
	}

canOrder : '', //是否能下单
accountGymStatus : '', //
timesConsumed : ''.//
gymTimesMax : '', //
```