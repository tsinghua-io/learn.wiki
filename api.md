API Document
================

### ROOT URL

api.learn.tsinghua.edu.cn/v1

### 中英支持

使用 HTTP Header 中的 `Accept-Language`

### Authentications

* `/login/`
    * `PUT` 登录用户
        * 参数:
        ```javascript
            {
                "id": "<学号>",
                "password": "<密码>"
            }
        ```

        * 服务器行为: 服务器随机生成一个token，并存储下来，设置一个expire时间。由于可能有多个设备，需要存储多个token。
        * 返回:
        ```javascript
            {
              "status": true, // false
              "access_token": "<token>", // 服务器随机生成
              "error": null, // 如果status为false, 则为一个说明失败原因的字符串
              "user": {
                        "id": "<学号>"，
                        "name": "<名字>",
                        "department": "<院系>",
                        "type": "undergraduate"  // master, phd, teacher
                      } // <shallow user>
            }
        ```
        * 客户端行为: 之后每个api的请求都会带上url参数 `?access_token=<token>`


RESTFUL API
----------------

每种资源都有 `shallow` 版本和 `full` 版本，shallow 版本用作预览。
