# request
在hTTP请求(GET/POST)的基础上，所有请求必须携带字段
> 
`{of:'json',channel:''}`

>  **channel** 的值详情参见[【全局定义】渠道ID](https://github.com/vincedotnet/fitshike2.0/wiki/%E3%80%90%E5%85%A8%E5%B1%80%E5%AE%9A%E4%B9%89%E3%80%91%E6%B8%A0%E9%81%93ID)

> **of** 字段的含义是客户端需求的数据格式，如果不发送，则SERVER会默认返回请求路径的view(html格式)

> 另外，当前client端的所有cookie必须随请求发送。


# response

SERVER接收到字段of = 'json'的请求时，会有如下格式的返回

> 
`{"code":int,"data":{},"cmd":[]}`

> 客户端接收到response后，按照**cmd->code->data**的次序解析

> cmd 的解释详见[【全局定义】CMD](https://github.com/vincedotnet/fitshike2.0/wiki/%E3%80%90%E5%85%A8%E5%B1%80%E5%AE%9A%E4%B9%89%E3%80%91CMD)


> 
code不为0，提示用户“网络错误”;
code为0时,表示成功,继续调用callback函数，把整个response传入，并解析data执行后续步骤





