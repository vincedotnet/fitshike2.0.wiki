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
  media : str //媒体（视频，音频）域名
}

versionUpdate : false or {BLOCK packageBrief}  [{BLOCK packageBrief}](https://github.com/vincedotnet/fitshike2.0/wiki/%E3%80%90%E5%85%A8%E5%B1%80%E5%AE%9A%E4%B9%89%E3%80%91-Block)   //有可升级包的时候返回packageBrief，否则返回false
```