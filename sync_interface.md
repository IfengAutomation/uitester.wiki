## Case同步接口说明

客户端上传case列表"ver_list",服务端比较数据状态决定同步策略.


客户端与服务端last_var是否一致 |客户端是否有更改 | 策略 
---|---|---
一致 | 无更改 | 无操作 
一致 | 有更改(update,delete) | 提交至服务器
不一致 | 无更改 | 更新至客户端
不一致 | 有更改 | 冲突,同步失败
无last_var| 有更改(new) | 提交至服务器

列表中包含任意一条有冲突的数据时,本次同步失败.服务器返回冲突数据列表.



**请求:** POST

**URL:** /case/sync

**身份认证:** 有

**请求数据格式**

||||
---|---|---
|ver_list||数据数组
||id|单条case的server_id|
||last_var|最后修改的时间戳|
||operation|操作类型(none,update,new,delete)|
||case|Json格式的case数据|


**请求数据例子:**

```json
{
    "ver_list":[
        {
            "id":1,
            "last_var":"2016-2-25 11:11:00",
            "operation":"update",
            "case": {}
        },
        {
            "id":2,
            "last_var":"2016-2-25 11:11:00",
            "operation":"none",
            "case":null
        },
        {
            "id":3,
            "last_var":"2016-2-25 11:11:00",
            "operation":"delete",
            "case":null
        },
        {
            "id":0,
            "last_var":"",
            "operation":"new",
            "case":{}
        }
    ]
}
```

**服务器返回数据格式**

||||
---|---|---
confliction||是否有冲突|
update_list||服务器向下同步数据列表|
||id|case id|
||operation|操作(new,update,delete)|
||case|Json格式case数据|

**服务器返回数据例子:**

```json
{
    "confliction":false,
    "update_list":[
        {},
        {}
    ]
}
```