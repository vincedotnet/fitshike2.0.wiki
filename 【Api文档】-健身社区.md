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

### 返回处理： ###
如果状态是没报名，在详细页面点击报名后应该直接在当前页面打开报名框（如果activityUser的姓名和电话有值就显示默认值上去)

## 1.2 activity.apply 用户报名 ##

### 请求url： ###

`/activity/view`

### 传参： ###
```
id: 活动id
name: 姓名
carryNum: 带多少人(integer)
phone: 电话(注意电话如果有默认值并且用户没改就不要上传了)
```

### 返回值： ###
```
activityBrief: {Block:activityBrief}
```


## 1.3 activity.order.detail 用户订单数据 ##

### 请求url： ###

`/activity/order/detail`

### 传参： ###
```
orderId: (可选)
activityId: （可选）没有orderId就传活动Id
```

### 返回值： ###
```
activityOrderDetail: {Block:activityOrderDetail}
```