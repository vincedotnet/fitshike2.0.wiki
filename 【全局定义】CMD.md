CMD的返回约定参见“Server和Client通信协议”。cmd的返回格式为{id1:{data}, id2:{data}, ...} 。比如，某个请求的返回可能是：{code:0, data:{}, cmd:{10:{'msg':'hello world'}, 20:{'route':'user.home', 'params':{}}}}

================  以下为各个CMD子功能定义 =================

***，普通提示 (toast)

ID： 10

DATA： 

            'msg'=>'', //toast message




***，路由跳转（redirect）

ID： 20

DATA： 

            'route'=>'', //要跳转的路由名称，路由定义参看 [此处](https://github.com/vincedotnet/fitshike2.0/wiki/%E3%80%90%E5%85%A8%E5%B1%80%E5%AE%9A%E4%B9%89%E3%80%91%E8%B7%AF%E7%94%B1)
            'params'=>[], //在跳转的路由上携带的需要回传给server的uri参数。如['name'=>'xxx', 'email'=>'aaa']
