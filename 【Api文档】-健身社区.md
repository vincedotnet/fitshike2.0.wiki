# 1.健身社区活动activity #
## 1.0 activity.lists 活动列表 ##

### 请求url： ###

`/activity/lists`

### 传参： ###
无

### 返回值： ###
```
activities : [
  {Block:activityTiny}
]
```

## 1.1 activity.view 活动详细页 ##


### 请求url： ###

`/activity/view`

### 传参： ###
id:活动id

### 返回值： ###
```
activityBrief: {Block:activityBrief}
activityUser: {Block:activityUser} //用户登录之后才返回对象，否则返回空数组
```