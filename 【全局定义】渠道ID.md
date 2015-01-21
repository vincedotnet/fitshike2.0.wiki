渠道ID，是把当前client的机体、推广渠道这些信息组合成一个ID并通知server的字符串。  每次对服务器请求（不管是post还是get）都要携带，参数名为 channel

Channel ID的组成规则为： shell_platform_number

例子：安卓自渠道，请求server时候须携带参数  channel=android_fit_010

=====================


============= PC =================

PC admin后台  =  pc_fit_001

PC gm后台  =  pc_fit_002

PC 自渠道  =  pc_fit_010

============= IPAD =================

ipad 自渠道 = ipad_fit_010

============= IPHONE =================

iphone 自渠道 = iphone_fit_010

============= ANDROID =================

android 自渠道 = android_fit_010

腾讯应用宝 = android_fit_020

360应用市场 = android_fit_060

豌豆荚 = android_fit_100

小米 = android_fit_120

百度开发者平台 = android_fit_140

华为应用市场 = android_fit_160

