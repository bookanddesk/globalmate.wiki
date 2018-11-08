
**1.功能说明**

       发送im未读模板消息提醒

**2.地址**

      /msg/unreadTempMsg?token={token}

**3.提交方式**

        post

**4.参数**

| 参数名            | 必须      | 默认值| 说明 |
| - | :-: | -: |-: | 
|id| 是|   || 
|fromUserId| 否|  当前用户id || 
|toUserId| 是|   |目标用户id| 
|needId| 否|   |需求id| 
|toChartId| 是|   || 
|msgInfo| 否|   |未读消息信息| 
|msgCount| 否|   |未读消息数| 
|fromDetail| 否|  true || 



**5.返回数据**
````

{
    "costTime":-1,
    "data":"",
    "msg":"",
    "otherData":null,
    "success":true
}
