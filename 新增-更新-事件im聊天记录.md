
**1.功能说明**

       新增事件im聊天记录，在选择去帮助时触发，根据needId，imChatId，uChatTargetId判断，若记录已存在则更新记录


**2.地址**

      /im/addChatRecord?token={token}

**3.提交方式**

        post

**4.参数**

| 参数名            | 必须      | 默认值| 说明 |
| - | :-: | -: |-: | 
|id| 否|   |记录id| 
|needId| 是|   |需求id| 
|uNeedId| 否|   |需求人id| 
|uNeedName| 否|   |需求人姓名| 
|imChatId| 否|   |im会话id| 
|uChatTargetId|否| 当前人id  |聊天发起者id| 
|uChatTargetName| 否|  当前人姓名 |聊天发起者姓名| 
|imChatCreateTime| 否|  true |聊天创建时间| 
|imChatModifyTime| 否|  true |聊天更新时间| 



**5.返回数据**
````
{
    "costTime": -1,
    "data": {
        "ext1": "",
        "ext2": "",
        "ext3": "",
        "id": "be43dca520554c4c863dcb247939396c",
        "imChatCreateTime": null,
        "imChatId": "01773028ca864985b6113c042626d68b",
        "imChatModifyTime": 1542788378000,
        "needId": "5ea36256132f42eca85e4f8b511a1e6a",
        "uChatTargetId": "692eed8e7e9243369a6d8a41f9b432f7",
        "uChatTargetName": "",
        "uNeedId": "ae28d99c4aeb480294a3108aefeec4a7",
        "uNeedName": "槛内人"
    },
    "msg": "",
    "otherData": null,
    "success": true
}
