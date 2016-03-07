一般的client -> server通信，都是client发送一个ajax请求，然后接收到server的响应后、调用相应的callback函数处理reponse数据。我们需要在此基础上，定义更高一级的协议，按照此协议把通信过程封装起来，每次发送和接收都必须通过封装后的函数执行。


# request
在hTTP请求(GET/POST)的基础上，所有请求必须携带字段，及其它预处理
> 
`{of:'json', channel:'',  ver:int, app:'fitshike'}`

>  **channel** 的值详情参见[【全局定义】渠道ID](https://github.com/vincedotnet/fitshike2.0/wiki/%E3%80%90%E5%85%A8%E5%B1%80%E5%AE%9A%E4%B9%89%E3%80%91%E6%B8%A0%E9%81%93ID)

> **of** 字段的含义是客户端需求的数据格式，如果不发送，则SERVER会默认返回请求路径的view(html格式)

> **ver** 字段的含义是客户端当前的版本号

> 另外，当前client端的所有cookie必须随请求发送。

> 另外，就在这里给url前面添加上全局变量的domain （若是js端则不需要）


# response

首先，把server响应回来的cookie给替换到本地（对移动端来说，就是做到和浏览器对cookie的处理一致）。

SERVER接收到字段of = 'json'的请求时，会有如下格式的返回

> 
`{"code":int,"data":{},"cmd":{}}`

> 客户端接收到response后，按照**cmd->code->data**的次序解析

> cmd 的解释详见[【全局定义】CMD](https://github.com/vincedotnet/fitshike2.0/wiki/%E3%80%90%E5%85%A8%E5%B1%80%E5%AE%9A%E4%B9%89%E3%80%91CMD)


> code的值决定了是否执行callback函数等进一步处理，具体判断如下：

      if (code==0) {

          调用callback函数，把整个response传入，并解析data执行后续步骤

      }elseif (code==100003 || code==100010) {

          不做任何事情;

      }else {

          提示用户“网络错误”（具体交互再定）;

      }


=========================


###  示例：js的通信封装代码



`Ang.ajax = function(args){
    args = $.extend({
        success:function(ret, suArgs){},//ret success
        suArgs:{},//success method argrement
        failed:function(ret, suArgs){},//ret error
        error:function(){},
        options:{}//ajax config
    },args);

    var options = $.extend({
        global:true,
        type:"POST",
        url:"",
        data:{},
        dataType:"json",//json,html,xml,text
        error:function(){},
        success:function(ret){//required ret
        },
        failed:function(ret){}
    },args.options);

    options.url = Config.domain + options.url; //这里没啥好处，就是客户端演示
    options.data.channel = Fit.Const.CHAN_PC_FIT;

    switch(options.dataType){
        case "json":
            options.data.of = 'json';
            options.success = function(ret){
                //TODO,如果平台登陆超时,就需要重新刷新当前页面以便用户重新登陆
                typeof Cmd === "object" && typeof Cmd.run === "function" && Cmd.run(ret);
                //Ang.debug(typeof Cmd === "object" && typeof Cmd.run === "function" && Cmd.run(ret));
                if(ret && ret.code === 0){
                    try{
                        //Ang.debug(ret);
                        args.success.call(this, ret, args.suArgs);
                    } catch(e) {
                        Fit.Util.popup({
                            "content": "哎呀！很抱歉，网页出错了！<br/>"+ e,
                            "btns": [{
                                "btnText": "重试",
                                "btnClass": "btn-confirm"
                            }],
                            "callback": function(type){
                                if(type === 'btn-confirm'){
                                    window.location.reload();
                                }
                            }
                        });
                    }
                }else{
                    //Ang.tips({ message:"主公！code等于"+ret.code+"了！", css:"f30 fb"});
                    args.failed.call(this, ret, args.suArgs);
                }//To determine the validity of ret
            };
            break;
        case "html":
            options.success=function(ret){
                args.success.call(this, ret);
            };
            break;
    }
    options.error = function(XMLHttpRequest, textStatus, errorThrown){
        Ang.debug("Ajax error",{"XMLHttpRequest":XMLHttpRequest,"textStatus":textStatus,"errorThrown":errorThrown,"errorHandler":args.error});
        Fit.Util.popup({
            "content": "网络不给力啊！请尝试刷新一下哟～"
        });
        args.error.call(this,XMLHttpRequest, textStatus, errorThrown);
    };
    options.url && $.ajax(options);
    return true;
};`