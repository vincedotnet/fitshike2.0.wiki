# 1.Before相关 #
## 1.1 intent.before   表单Before页面 ##

### 请求url： ###

`/intent/before`

### 传参： ###
```
id:目标记录的ID，从前一个页面的server端获取(user.home的birthId)
```

### 返回值： ###
```
intent : { //目标数据
  id:'', 
  title:'',  
  coverSmallUrl:'', //封面小图
}

lastTargets : { //上一次before的身体数据（target），可能为空，如果有则预输入到表单上
  'height':{'value':'173'}, //凡是身体数据的值，就当是字符串，直接粘贴到表单上即可
  'weight':{'value':'67'},
  ...
}

photo:'' //空字符串或者照片的相对url

canEdit : 布尔值。本表单能否编辑。
```

## 1.2 intent.before.store   表单Before上传 ##

### 请求url： ###

`/intent/before/store`

### 传参： ###
```
id:目标记录的ID，从前一个页面的server端获取(user.home的birthId)
targets:身体数据数组 表单的name分别是targets[height], targets[weight] 这样的格式
上传照片：(可选)。文件形式下key=photo, base64形式下key=photo_str。两种只能传一种。文件格式限制在jpg(jpeg),png, 大小限制在2M，尺寸限制在1280以下。
```

### 返回值： ###
```
无，等UI的设计

```

## 1.3 intent.after   表单After页面 ##

### 请求url： ###

`/intent/after`

### 传参： ###
```
和intent.before一样
```

### 返回值： ###
```
和intent.before一样
```

## 1.4 intent.after.store   表单After上传 ##

### 请求url： ###

`/intent/after/store`

### 传参： ###
```
和intent.before.store一样
```

### 返回值： ###
```
无
```


## 1.5 intent.report   报表 ##

### 特殊说明 ###
这个页面是不需登录即可访问、可分享的。所以返回的数据里会有该记录的实际用户(isMe, userBrief)等，前端作交互和链接的时候需做一些判断。

### 请求url： ###

`/intent/report`

### 传参： ###
```
id:目标记录的ID
```

### 返回值： ###
```
isMe : 布尔值。为true表示报表是本用户的。false表示是其他用户的。

ending : 布尔值。 为true的时候要提示用户可以创建新计划（同时也应该要看isMe是否==true）

userBrief : { //该计划所属用户的数据
  id : '' //用户ID
  name : '' //用户name
}

recordDetail : {

  id : '' //目标记录的ID
  passedNum : int //完成训练的次数
  percent: int //完成训练的百分比
  start:'', //训练计划开始时间
  end:'', //训练计划结束时间
  status : '' //状态码，参看intent.lists

  sourceIntent: { //目标的数据  
    id:'', 
    title:'',  
    coverSmallUrl:'', //封面小图
  }

  bePhoto:'' //空字符串或者before照片的相对url
  afPhoto:'' //空字符串或者after照片的相对url

  beTargets : { //before 身体数据， 可能返回空数组
    height:{value:''},
    ...
  }
  afTargets : { //after 身体数据，可能返回空数组
    height:{value:''},
    ...
  }
  compares : { //before 和 after对比的数据,字符串。可能返回空数组
    height:{value:''},
    ...
  }
}

targetReports : { //图报表，可能返回空数组。常量定义看【全局常量】指标数据
  'pushups60s' : [
    {
       'value' : '' //指标的值
       'x' : int //该值的时间戳(横坐标)
    },
    ...
  ],
  '''
}
```