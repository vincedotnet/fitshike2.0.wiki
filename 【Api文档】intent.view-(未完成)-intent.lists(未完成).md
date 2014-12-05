##1.intent.view , intent.lists api 页面

###1.1 intent.view 页面

### 请求url:
    /intent/view

### 传参
`    {`
      `id : 'intentId' //训练计划id`
    `}`

### 返回值

`    intentDetail：{`
    	`id :'',`
		`title : '', `
		`coverSmallUrl : '', //封面小图`
		`intro : '' //图文介绍`
    `}`

    `birthType :''`

    `birthId :''`

###1.2 intent.lists 页面

### 请求url
	/intent/lists

###传参
无

###返回值

`	intents : [ //目标列表`
	  `{`
	    `id:'', `
	    `title:'',  `
	    `coverSmallUrl:'', //封面小图`
		`intro : '',//图文简介`
		`status : '' //状态码，10代表选择了训练计划，但是没有参与任何课程，20代表正在进行还有课程没训练完，30代表完成课程但是没有提交after,40代表完成并且提交了after`
	  `},`
	  `...`
	`]`







