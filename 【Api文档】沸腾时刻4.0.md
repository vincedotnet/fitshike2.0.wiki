## 1.1 沸腾时刻4.0##

沸腾时刻4.0，需要在所有请求中增加参数,app=fitcoach

## 1.1.1 体型列表##
### 请求url： ###

`/somatotype/choose`

### 传参： ###
```
无
```

### 返回值： ###
```
hasChosen: boolean //是否已经选择过体型了
somatotype:[
	//参照 somatotypeBrief
	...
],

lastTargets:[
	//用户之前填写的体型数据和照片，参考下面的api
]
```

### 返回处理： ###

```
无
```
## 1.1.2 添加身体数据##
### 请求url： ###

`/physical/add`

### 传参： ###
```
targets:身体数据数组 表单的name分别是targets[height], targets[weight] 这样的格式
photo:照片
```

### 参数说明： ###
```
目前需要上传的数据，以及大小范围
targets[height], //身高(cm) 80-260
targets[weight]，//体重(kg) 20-350
targets[neckcircum], //颈围(cm)10-80
targets[forerarmcircum], //前臂围(cm) 10-80
targets[upperarmcircum], //上臂围(cm) 3-100
targets[bustline], //胸围(cm) 20-260
targets[waistline],//腰围(cm) 10-200
targets[hipline],//臀围(cm) 10-260
targets[thighcircum],//大腿围(cm) 5-160
targets[shankcircum],//小腿围(cm) 1-100
targets[zuozijinglilashen],//坐姿静力拉伸(cm) -50~50
targets[pushups60s],//一分钟仰卧起坐 1-220
targets[crunch60s]，//一分钟俯卧撑 1-420

```

### 返回值： ###
```
无

```

### 返回处理： ###

本地保存身体数据信息，然后展示一下即可。

## 1.1.3 设置目前体型和期望体型 ##
### 请求url： ###

`/somatotype/setup`

### 传参： ###
```
current:str, //当前体型id
expectation:str, //期望获得的体型
```

### 返回值： ###
```
无
```

### 返回处理： ###

```
无
```


## 1.1.4 训练首页 ##
### 请求url： ###

`/schedule/index`

### 传参： ###
```
无
```

### 返回值： ###
```
userBrief ：//参照block userBrief
needStartNextSchedule : boolean //如果当前阶段已经完成会有这个值返回
course:[],//参考Block courseWithScheduleDetail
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
```

### 返回处理： ###

```
如果 needStartNextSchedule == true，就不再显示今日课程。而是给出开启下一个阶段和重新选择体型的按钮。 
```



## 1.1.5 播放视频 ##
### 请求url： ###

`/schedule/course/play`

### 传参： ###
```
无
```

### 返回值： ###
```
events, //课程播放的事件，参考course.play
videoUrlList, //视频的播放url //参考上面api
playId, //课程的播放id 这里暂时用不到
courseType //课程类型 也是用不到
```

### 返回处理： ###

```
无
```

## 1.1.6 结束视频 ##
### 请求url： ###

`/schedule/course/end`

### 传参： ###
```
无
```

### 参数说明： ###
```
判断视频是否播放这个逻辑是在客户端维护。包括课程的暂停。等等逻辑都是。
最好是依据playId 和播放时间点的hash对，来记录状态 例如。
playId : time //
```

### 返回值： ###
```
无
```

### 返回处理： ###

```
无
```

## 1.1.7 选择课程难易 ##
### 请求url： ###

`/schedule/ease`

### 传参： ###
```
无
```

### 参数说明： ###
```
如果选择了课程难就请求这个接口。如果是选择容易，就不做任何处理。
```

### 返回值： ###
```
无
```

### 返回处理： ###

```
无
```



## 1.1.8 结束今日课程 ##
### 请求url： ###

`/schedule/done`

### 传参： ###
```
targets :[] //这个是填写的课后训练的数据（具体值未确定，可以先不传递。只在本地校验）
targets[basketball] //篮球
targets[badminton] //羽毛球
targets[tennis] //网球
targets[soccer] //足球
targets[pingpong] //乒乓球
targets[squash] //壁球
============
targets[lightrun30min] //30分钟慢跑
targets[hike30min] //30分钟徒步
targets[cycle40min] //40分钟自行车
targets[briskwalk] //快步走
=============
targets[taichi] //太极
targets[skiprope20min] //20分钟跳绳
targets[jogandjumping30min] //30分钟原地跑及开合跳
=============
targets[dancing] //跳舞
targets[boxing] //拳击
targets[circuittraining] //循环训练
```


### 返回值： ###
```
canStartNextSchedule: boolean //如果这个是true的话就需要显示开启下一阶段的按钮以及重新选择体型的按钮
```

### 返回处理： ###

```
无
```

## 1.1.9 开始新的训练阶段 ##
### 请求url： ###

`/schedule/advance`

### 传参： ###
```
无
```


### 返回值： ###
```
无
```

### 返回处理： ###

```
请求返回后，刷新首页即可
```
