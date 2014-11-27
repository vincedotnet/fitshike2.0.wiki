# 1.user.home API #
## 1.1 user.home页面 ##

### 请求url： ###

`/user/home`

### 传参： ###
```
无
```

### 返回值： ###
```
flowFlags= { //本页面有多种状态，显示哪种状态依据flowFlags的键值而定。注意！！以下键值不一定返回，需要先判断是否存在
  noIntent:boolean, //true表示没有任何目标，参见 web-home-nothing.png
  endPlay:boolean, //true表示目标课程完成，参见 web-home-end-but-not-closed.png
  showBefore:boolean, //true表示需要显示before大图标，参见 web-home-side.png
  showAfter:boolean, //true表示需要显示after大图标，参见 web-home-side.png
}

courses = { //课程, 按日期顺序排序
  20141112:{
    id:'',
    id:'',     
  },
  ...
}
```