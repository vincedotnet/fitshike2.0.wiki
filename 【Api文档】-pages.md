## 1.1 configs 客户端获取全局配置 ##

### 请求url： ###

`/configs`

### 传参： ###
```
无
```

### 返回值： ###
```
domains: { //域名，格式例如：asset.fitshike.com
  api : str //api域名
  asset: str //静态文件（css,js）域名
  photo: str //图片域名
  media : str //（web专用） 媒体（视频，音频）域名
  media_app : str //（app专用） 媒体（视频，音频）域名
}

versionUpdate : false or {BLOCK=packageBrief} //有可升级包的时候返回packageBrief，否则返回false

contacts : {
  serviceTel : ['0755-86503630', '15818675272', ...] // 客服电话数组
}

chats : {
  appKey : str //聊天服务appKey
}
```
