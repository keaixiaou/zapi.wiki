#### Table of contents

- [1 Userinfo](#1-Userinfo)
    - [1.1  获取用户信息 - GetUserinfo](#11-getuserinfo)
    - [1.2  更新用户消保金 - updateBail](#12-updatebail)
    - [1.3  更新用户余额 - updateBalance](#13-updatebalance)
    - [1.4  更新用户冻结金额 - UpdateBalanceFrozen](#14-updatebalancefrozen)
    - [1.5  更新用户积分 - updateCoin](#15-updatecoin)
    - [1.6  更新用户冻结积分 - updateCoinFrozen](#16-updatecoinfrozen)
    - [1.7  创建用户 - createUserinfo](#17-createuserinfo)

- [2 UserinfoRisklist](#2-UserinfoRisklist)
    - [2.1  解除风险用户 - delRisk](#21-delrisk)
    - [2.2  获取风险用户列表 - getRiskListIds](#22-getrisklistids)
    - [2.3  新增风险用户 - addRisk](#23-addrisk)

- [3 UserinfoAddress](#3-UserinfoAddress)
    - [3.1  获取用户地址信息 - getAddress](#31-getaddress)
    - [3.2  更新用户地址 - updateAddress](#32-updateaddress)
    - [3.3  更新默认地址 - updateAddressType](#33-updateaddresstype)
    - [3.4  创建用户地址 - createAddress](#34-createaddress)
    - [3.5  删除用户地址 - deleteAddress](#35-deleteaddress)

- [4 UserinfoBlacklist](#4-UserinfoBlacklist)
    - [4.1  获取黑名单用户 - getBlackListData](#41-getblacklistdata)
    - [4.2  获取将用户拉入黑名单的用户列表 - getFromBlackListData](#42-getfromblacklistdata)
    - [4.3  如果存在则取消黑名单 如果不存在则插入或更新status字段 - updateBlackListData](#43-updateblacklistdata)
    - [4.4  获取异常用户 - getExceptionUserList](#44-getexceptionuserlist)


# 1 Userinfo
## 1.1-GetUserinfo
* Userinfo.GetUserinfo
* desc : 获取用户信息
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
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
        "idCode": "",
        "tradePassword": "",
        "coin": 10,
        "snsJson": "{\"openid\":\"ozcY5t5U9VEJpznUVUtobTkq_L3s\",\"nickname\":\"难得糊涂\",\"sex\":0,\"language\":\"zh_CN\",\"city\":\"\",\"province\":\"\",\"country\":\"中国\",\"headimgurl\":\"http:\\\/\\\/wx.qlogo.cn\\\/mmopen\\\/20170610LnnxlLbHA7LLCbZXQOwKpnyjWZ2xta0d49gr2QwtGNH7kpPryRWM6lZHztjKwj0TNhceKTCfzqHKkDicCwg3VlKsrwkBIicctO\\\/0\",\"privilege\":[],\"unionid\":\"o_Jgat9KtnueqSfJZu2nCud5y7rM\",\"userinfoCenterType\":2,\"subscribe\":1}",
        "isSubscribe": 1,
        "memberTime": 0,
        "uri": "1706101547twFjUB",
        "buyerLevelScores": 0,
        "memberLevelScores": 0,
        "creditsJson": "",
        "balanceFrozen": 0,
        "sellerLevelScores": 0,
        "lastPayMethod": "balance",
        "bail": 0,
        "bailTime": 0,
        "": [],
        "name": "",
        "balance": 0,
        "coinFrozen": 10,
        "userinfoJson": "",
        "rate": 0,
        "scene": "",
        "systemBzj": 0,
        "id": 104,
        "sysMessageNum": 0
    }
}
```
## 1.2-updateBail
* Userinfo.updateBail
* desc : 更新用户消保金
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|userinfoId|
|bail|int|消保金|
|bailTime|int|时间戳|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
{
    "code": 200,
    "data": 1
}
```
## 1.3-updateBalance
* Userinfo.updateBalance
* desc : 更新用户余额
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|userinfoId|
|money|int|金额|
|frozenMoney|int|冻结的金额|
|payMethod|string|支付方式:'balance','weixin','alipay','bank','qpay'|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|
|data|否|bool|false表示失败，如支付方式不对|

* return:

```
example0:
{
    "code": 200,
    "data": 1
}
example1:
{
    "code": 200,
    "data": false
}
```
## 1.4-UpdateBalanceFrozen
* Userinfo.UpdateBalanceFrozen
* desc : 更新用户冻结金额
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|userinfoId|
|balanceFrozen|int|冻结的金额|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
{
    "code": 200,
    "data": 1
}
```
## 1.5-updateCoin
* Userinfo.updateCoin
* desc : 更新用户积分
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|userinfoId|
|coin|int|积分|
|frozenCoin|int|冻结积分|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
{
    "code": 200,
    "data": 1
}
```
## 1.6-updateCoinFrozen
* Userinfo.updateCoinFrozen
* desc : 更新用户冻结积分
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|userinfoId|
|frozenCoin|int|冻结积分|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
{
    "code": 200,
    "data": 1
}
```
## 1.7-createUserinfo
* Userinfo.createUserinfo
* desc : 创建用户
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|sns|map string|sns信息|
|sysMessageNum|int|系统消息数|
|scene|string|scene|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
# 2 UserinfoRisklist
## 2.1-delRisk
* UserinfoRisklist.delRisk
* desc : 解除风险用户
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|用户id|
|sType|string|类型|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|
|result|否|int|非0表示成功|

* return:

```
example0:
[]
```
## 2.2-getRiskListIds
* UserinfoRisklist.getRiskListIds
* desc : 获取风险用户列表
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|sType|string|类型|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
## 2.3-addRisk
* UserinfoRisklist.addRisk
* desc : 新增风险用户
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|用户id|
|sType|string|状态，买家buyer|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
# 3 UserinfoAddress
## 3.1-getAddress
* UserinfoAddress.getAddress
* desc : 获取用户地址信息
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|用户id|
|iDefault|int|类型；1:全部；2：默认；3：退货地址|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
{
    "code": 200,
    "data": {
        "73": {
            "addressDetailInfo": "白纸坊西街6号院2号楼5|门402室",
            "nationalCode": "110102",
            "addressCountiesThirdStageName": "西城区",
            "addressPostalCode": "100054",
            "err_msg": "edit_address:ok",
            "proviceFirstStageName": "北京市",
            "telNumber": "13661354563",
            "userName": "董富强",
            "addressCitySecondStageName": "北京市"
        },
        "default": 73,
        "return_default": 73
    }
}
example1:
{
    "code": 200,
    "data": {
        "addressDetailInfo": "白纸坊西街6号院2号楼5|门402室",
        "addressPostalCode": "100054",
        "err_msg": "edit_address:ok",
        "nationalCode": "110102",
        "proviceFirstStageName": "北京市",
        "telNumber": "13661354563",
        "userName": "董富强",
        "addressCountiesThirdStageName": "西城区",
        "addressCitySecondStageName": "北京市"
    }
}
```
## 3.2-updateAddress
* UserinfoAddress.updateAddress
* desc : 更新用户地址
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|addressId|int|地址id|
|data|map string|地址内容|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
## 3.3-updateAddressType
* UserinfoAddress.updateAddressType
* desc : 更新默认地址
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|用户id|
|addressId|int|地址id|
|iType|int|类型:1,2,3|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
## 3.4-createAddress
* UserinfoAddress.createAddress
* desc : 创建用户地址
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|用户id|
|data|map string|地址内容|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
## 3.5-deleteAddress
* UserinfoAddress.deleteAddress
* desc : 删除用户地址
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|addressId|int|地址id|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
# 4 UserinfoBlacklist
## 4.1-getBlackListData
* UserinfoBlacklist.getBlackListData
* desc : 获取黑名单用户
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|用户id|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
## 4.2-getFromBlackListData
* UserinfoBlacklist.getFromBlackListData
* desc : 获取将用户拉入黑名单的用户列表
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|用户id|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
## 4.3-updateBlackListData
* UserinfoBlacklist.updateBlackListData
* desc : 如果存在则取消黑名单 如果不存在则插入或更新status字段
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|
|userinfoId|int|用户id|
|toUserinfoId|int|被拉入黑名单的用户id|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
## 4.4-getExceptionUserList
* UserinfoBlacklist.getExceptionUserList
* desc : 获取异常用户
* param:

| 字段        |  类型           | 说明  |
| ------------- |:-------------:|:-------------:|

* output:

| 字段        |   可否不返回 | 字段类型          | 说明  |
| ------------- |:-------------:|:-------------:|-----:|

* return:

```
example0:
[]
```
