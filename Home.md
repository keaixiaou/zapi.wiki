#### Table of contents

- [1 Userinfo](#1-Userinfo)
    - [1.1  获取用户信息 - GetUserinfo](#11-getuserinfo)

- [2 UserinfoRisklist](#2-UserinfoRisklist)
    - [2.1  解除风险用户 - GelRisk](#21-gelrisk)


# 1 Userinfo
## 1.1-GetUserinfo
* .Userinfo/GetUserinfo
* desc : 获取用户信息
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|-----:|
|centerId|string|用户中心id|
|fields|[]string|字段名字符串数组|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|
|uri|否|string|uri|
|id|否|int|用户id|
|coin|否|int|用户金币|

* return:

```
example0:
{
    "code": 200,
    "data": {
        "uri": "1706101547twFjUB",
        "id": 104,
        "coin": 10
    }
}
```
# 2 UserinfoRisklist
## 2.1-GelRisk
* .UserinfoRisklist/GelRisk
* desc : 解除风险用户
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|-----:|
|userinfoId|id|用户id|
|iType|string|类型|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|
|result|否|int|非0表示成功|

* return:

```
example0:
[]
```
