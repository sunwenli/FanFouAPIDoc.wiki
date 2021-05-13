# GET/POST /account/verify_credentials

检查用户名密码是否正确

## 路径

    http://api.fanfou.com/account/verify_credentials.[json|xml]

## 调用方法

    POST, GET

## 条件限制

    用户登陆

## 参数

### mode

- 作用: 当`mode=default`(默认)时,返回消息中用户信息包含用户自定义profile.`mode=lite`, profile不会包含在返回信息中

- 格式: `mode=[default|lite]`

- 字段说明: 可选

### format

- 作用: 当format=html时,返回消息中@提到的用户,网址等输出html链接

- 格式: format=html

- 字段说明: 可选

### callback

- 作用: 当使用json格式时,生成的json对象将作为参数传给指定的javascript函数

- 格式: callback=javascript函数名

- 字段说明: 可选

## 返回值

### 成功

返回用户信息

- HTTP Status Code
    `200 OK HTTP/1.1`

- 返回值

        * json格式
       
        返回 user json 格式参见 [[users.show]]
        {
            "id": "aidaofan",
            "name": "城007",
            "screen_name": "城007",
            "unique_id": "~-fbCHhzp-qA",
            "location": "北京 昌平区",
            "gender": "男",
            "birthday": "1992-10-06",
            "description": "已婚已育",
            "profile_image_url": "https://s3.meituan.net/v1/mss_3d027b52ec5a4d589e68050845611e68/avatar/s0/01/3s/ad.jpg?1620413525",
            "profile_image_url_large": "https://s3.meituan.net/v1/mss_3d027b52ec5a4d589e68050845611e68/avatar/l0/01/3s/ad.jpg?1620413525",
            "url": "http://fanfou.com/aidaofan",
            "protected": false,
            "followers_count": 4,
            "friends_count": 14,
            "favourites_count": 0,
            "statuses_count": 12,
            "photo_count": 1,
            "following": false,
            "notifications": false,
            "created_at": "Thu Jun 01 05:50:20 +0000 2017",
            "utc_offset": 28800,
            "profile_background_color": "#E9F0DB",
            "profile_text_color": "#8D7947",
            "profile_link_color": "#AF838C",
            "profile_sidebar_fill_color": "#F4F8ED",
            "profile_sidebar_border_color": "#CEDDC2",
            "profile_background_image_url": "https://static.fanfou.com/img/bg/17.png",
            "profile_background_tile": true,
            "status": {
                "created_at": "Wed May 12 14:07:13 +0000 2021",
                "id": "NdpANoNqtXc",
                "rawid": 260326413,
                "text": "@.rex 老哥，我申请了一个饭否的应用，未审核，麻烦问下你有没有通过的权限，帮忙通过一下，谢谢 🤝",
                "source": "网页",
                "truncated": false,
                "in_reply_to_lastmsg_id": "eIyvVDWSkwk",
                "in_reply_to_user_id": "zhasm",
                "favorited": false,
                "in_reply_to_screen_name": ".rex"
            }
        }

### 失败

- HTTP Status Code
    `401 Unauthorized HTTP/1.1`
