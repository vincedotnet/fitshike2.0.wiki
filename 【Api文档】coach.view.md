# 1.教练API #
## 1.1 coach.view 页面  ##

### 请求url： ###

`/coach/view`

### 传参： ###
```
{id:'教练id'}
```

### 返回值： ###
```
coachDetail :  //教练详情
  {
    id:'', 
    userId:'', //教练对应的用户Id
    name:'',  
    coverBigUrl:'', //封面大图
    intro:'', //教练一句话介绍
    detail:'', //教练详情
    courses:[{ // 教练的课程数组  最多20条数据
            id:'', //课程id
	    title:'', //课程标题
	    coverSmallUrl:'', //课程封面图
	    duration:'', //视频时长（秒数）
    }, ...] 
  }

birthType : '' //请求comment(评论用户)
birthId : '' //请求comment(为用户id)

```