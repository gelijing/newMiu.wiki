登录/login：
   userName String 用户名
   password String 密码
注册/register：
   userName String 用户名
   password String 密码
退出/exit：
   userName String 用户名
优惠券查询/coupons/getCouponsList:
   入参：categoryUuid 类目id  
        pageNum 页码
        pageSize 每页条数
   出参：
    "code": 10000,
    "msg": "成功",
    "data": {
        "couponsList": [
            {
                "id": 1,
                "uuid": "123471",
                "title": "gegge",
                "money": 123,
                "address": "fag",
                "description": "egf",
                "categoryUuid": 333,
                "startTime": null,
                "endTime": null,
                "createTime": "2019-11-15T12:04:31.000+0000",
                "updateTime": "2019-11-15T12:04:31.000+0000",
                "deleteData": 1
            },
            {
                "id": 2,
                "uuid": "123472",
                "title": "gegge",
                "money": 123,
                "address": "fag",
                "description": "egf",
                "categoryUuid": 333,
                "startTime": null,
                "endTime": null,
                "createTime": "2019-11-15T12:04:42.000+0000",
                "updateTime": "2019-11-15T12:04:42.000+0000",
                "deleteData": 1
            }
        ],
        "totalNum": 10
    }
   