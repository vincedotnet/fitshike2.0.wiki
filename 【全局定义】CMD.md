CMD的返回约定参见“Server和Client通信协议”。cmd的返回格式为{id1:{data}, id2:{data}, ...} 。比如，某个请求的返回可能是：{code:0, data:{}, cmd:{'c10':{'msg':'hello world'}, 'c20':{'route':'user.home', 'params':{}}}}

================  以下为各个CMD子功能定义 =================

***，普通提示 (toast)

ID： c10

DATA： 

            'msg'=>'', //toast message



======================

***，路由跳转（redirect）

ID： c20

DATA： 

            'route'=>'', //要跳转的路由名称，路由定义参看“【全局定义】路由”
            'params'=>{}, //可选。在跳转的路由上携带的需要回传给server的uri参数。如{'name'=>'xxx', 'email'=>'aaa'}

备注： 对于移动端app来说，每次跳转到一个页面应该都会向server发出一个与route对应的url请求(可能是跳转前，也可能是跳转后，按client自己定)，来获取渲染该页面所需要的数据（这里的流程与CMD无关）。所以，如果是根据cmd来做路由跳转的，就把cmd里面的params携带到该url请求中去即可。

=======================
