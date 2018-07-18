
**1.功能说明**

       头像等图片上传时采用前端直传alioss的方式，上传前调此接口获取policy。
具体可参考[JavaScript客户端签名直传](https://help.aliyun.com/document_detail/31925.html?spm=a2c4g.11186623.4.2.8tqqQ3)

**2.地址**

      /file/ossPolicy

 

**3.提交方式**

        get

**4.参数**

| 参数名            | 必须      | 默认值| 说明 |
| - | :-: | -: |-: | 



**5.返回数据**
````
#policy信息
{
    "costTime": 3793,
    "data": {
           "accessid":"6MKOqxGiGU4AUk44",
           "host":"http://post-test.oss-cn-hangzhou.aliyuncs.com",
           "policy":"eyJleHBpcmF0aW9uIjoiMjAxNS0xMS0wNVQyMDoyMzoyM1oiLCJjxb25kaXRpb25zIjpbWyJjcb",
           "signature":"I2u57FWjTKqX/AE6doIdyff151E=",
           "expire":1446726203,
           "dir":"user-dir/"
           },
    "success": true
}
````




