CMD的处理约定参见“Server和Client通信协议”。

cmd的返回格式为：{id1:{'cList':数组}, id2:{'cData':对象}, ...} 。

为什么有cList和cData的分别？ 某些子功能是可以循环执行多次的，这些子功能就一定会返回cList。反之，只能执行一次的就一定会返回cData。请根据不同的子功能ID来决定获取cList还是cData。

例如：某个请求的返回可能是：

`cmd:{`

  `'c10':{'cList':{`

    `[{'msg':'hello world'}, {'msg':'hello world22'}, ...], `

  `}},`

  `'c20':{'cData':{'route':'user.home', 'params':{}}}`

`}`


================  以下为各个CMD子功能定义 =================

******** 升级通知 ********

ID标识： c05

cData： { block packageBrief }

备注： 当code=100010的时候，会返回这个CMD（其它情况下也可能返回本CMD，code和cmd的关系参看通信协议文档）。
     因此，当code等于该值的时候，不处理任何事情（既不报错也不调用返回函数）。

======================

***，普通提示 (toast) 

ID标识： c10

cList： 

            'msg'=>'', //toast message

备注： 这个功能应该是可以同时显示多个toast的

======================

******** 错误or警告提示 (alert)  ********

ID标识： c11

cList： 

            'title'=>'', // title            
            'msg'=>'', // message

备注： 这个功能应该是可以同时显示多个alert的

======================

******** 路由跳转（redirect） ********

ID标识： c20

cData： 

            'route'=>'', //要跳转的路由名称，路由定义参看“【全局定义】路由”
            'params'=>{}, //(可选)。在跳转的路由上携带的需要回传给server的uri参数。如{'name'=>'xxx', 'email'=>'aaa'}

备注： 对于移动端app来说，每次跳转到一个页面应该都会向server发出一个与route对应的url请求(可能是跳转前，也可能是跳转后，按client自己定)，来获取渲染该页面所需要的数据（这里的流程与CMD无关）。所以，如果是根据cmd来做路由跳转的，就把cmd里面的params携带到该url请求中去即可。

=======================