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
                // <shallow user>
              }
            }
        ```
        * 客户端行为: 之后每个api的请求都会带上url参数 `?access_token=<token>`


API设计
----------------

每种资源都有 `shallow` 版本和 `full` 版本，shallow 版本用作预览。

### Response相关

Response的`Content-Type` header，若无特别说明，都需指定为
```
Content-Type: application/json; charset=utf-8
```
如果需要返回的json中有属性为 `null`， 不返回该属性。

Response可能返回的`HTTP status code`如下：
* `200 Ok`： `GET`成功。同时response header里需要现在该资源的etag。
* `201 Created`：POST新建成功或者PUT更新成功。同时response header里需要现在该资源的etag。
* `304 Not Modified`：将服务器端资源计算的etag与request header里的etag对比，如果资源没有改变。
* `400 Bad Request`：请求的语法或格式不正确。如果需要提供进一步详细的错误信息，返回的json采取以下格式：
  ```javascript
  {
    errors: {
      name: "<具体错误原因   eg.表单哪里不合法等>"
    }
  ｝
  ```

* `401 Unauthorized`：用户没有权限访问某资源。
* `401 Unauthorized`：该资源不存在。使用与`用户无权限访问资源时`一样的返回值(而不是`404 Not Found`)，避免向无权限用户透露资源的存在信息。


Resources and Actions
------------------------

### Users

#### TYPE

```javascript
  {
  "id": "<学号>",
  "name": "<名字>",
  "department": "<院系>",
  "type": "undergraduate",  // master, phd, teacher

  // Only in full type.
  "class": "<班级>", // 可能为null
  "gender": "male",  // female, unknown
  "email": "<email>", // 可能为null
  "phone": "<phone number>" // 可能为null
  }
```

#### ACTIONS

* `/users/{id}`
* `/users/me`
    * `GET` 获取某人信息
        * 返回：full_user
    * `PUT` 更新某人信息
        * 参数：
        ```javascript
        {
        "email": "<new_email>",
        "phone": "<new_phone_number>"
        }
        ```
        * 返回：full_user
        * 权限：本人
* `/users/{id}/teaching`
    * `GET` 所教的课列表
        * 返回：shallow_course 列表
* `/user/{id}/coteach`
    * `GET` 合教的课列表
        * 返回：shallow_course 列表
* `/users/{id}/attending`
    * `GET` 上的课列表
        * 返回：shallow_course 列表
* `/users/{id}/assisting`
    * `GET` 担任助教的课列表
        * 返回：shallow_course 列表

### Courses

#### TYPE

```javascript
{
  "id": "2015-2016-1-30230964-2",
  "name": "通信与网络",
  "teacher": {
    // shallow_user
  },
  "school_year": "2015-2016",
  "semester": "autumn",  // spring, summer, winter

  // Only in full type.
  "course_number": "30230783",
  "course_sequence": "1",
  "credit": 2,
  "hour": 16,
  "description": "...",
  "students_count": 128
}
```

#### ACTIONS

* `/courses/{id}`
    * `GET` 课程信息
        * 返回：full_course
    * `PUT` 修改课程信息
        * 参数：
        ```javascript
        {
          "description": "...",
          // 是不是需要参考教材等
        }
        ```
        * 返回：full_course
        * 权限：本课老师/被赋予了该权限的助教
* `/courses/{id}/teachers`
    * `GET` 教师列表
        * 返回：shallow_user 列表
* `/courses/{id}/assistants`
    * `GET` 助教列表
        * 返回：shallow_user 列表
* `/courses/{id}/students`
    * `GET` 学生列表
        * 返回：shallow_user 列表
        * 权限：本课老师，助教

### Announcements

#### Type

```javascript
{
  "course_id": "2015-2016-1-30230964-2",
  "number": 1,
  "title": "第一讲 课件更新已上传",
  "owner": {
    // shallow_user
  },
  "created_at": "",
  "updated_at": "",
  "important": false,

  // Only in full type.
  "body": ""
}
```

#### ACTIONS

* `/courses/{id}/announcements`
    * `GET` 公告列表
        * 返回：shallow_announcement 列表
    * `POST` 发布新公告
        * 参数：
        ```javascript
        {
            "title": "",
            "body": "",
            "important": false
            }
            ```
        * 返回 full_announcement
        * 权限：本课老师/被赋予该权限的助教
* `/courses/{id}/announcements/{number}`
    * `GET` 公告
        * 返回：full_announcement
    * `PUT` 更新公告
        * 参数：同 POST 新公告
        * 返回：full_announcement
        * 权限：本课老师/被赋予该权限的助教
    * `DELETE` 删除公告
        * 权限：本课老师/被赋予该权限的助教

### FILES

#### TYPE

```javascript
{
  "course_id": "2015-2016-1-30230964-2",
  "number": 2,
  "category": ["电子资源"],
  "title": "",
  "description": "",
  "filename": "",
  "size": 34580,
  "created_at": "2016-01-01T22:02:23+08:00",
  "updated_at": "2016-01-01T22:02:23+08:00",
  "url": "https://",
  // 新版新加的属性
  "owner": "<name>"
}
```

#### ACTIONS

* `/courses/{id}/files`
    * `GET` 文件列表
        * 返回：shallow_file 列表
    * `POST` 上传新文件
        * 参数：使用 `multipart` 上传文件，第一部分为 json，第二部分为文件
        ```javascript
        {
            "category": ["电子资源"],
            "title": "",
            "description": "",
            "important": false
            }
        ```
        * 返回：full_file
        * 权限：本课老师/助教
* `/courses/{id}/files/{number}`
    * `GET`  文件
        * 返回：full_file
    * `PUT` 更新文件
        * 参数：同 POST 新文件
        * 返回：full_file
        * 权限：本课老师/助教
    * `DELETE` 删除文件
        * 权限：本课老师/助教

### Homeworks

#### Type

```javascript
{
  "course_id": "2015-2016-1-30230964-2",
  "number": 4,
  "title": "第三次实验报告",
  "created_at": "2016-01-01T22:02:23+08:00",
  "updated_at": "2016-01-01T22:02:23+08:00",
  "begin_at": "2016-01-01T22:02:23+08:00",
  "due_at": "2016-01-11T23:59:59+08:00",
  "submissions_count": 18,
  "marks_count": 17,

  // Only in full type.
  "max_soore": 100,
  "body": "请按照实验报告模板进行编辑。",
  "attachments": [
    {
      "filename": "",
      "size": 32940,
      "url": "https://"
    }
  ]
}
```

#### ACTIONS

* `/courses/{id}/homeworks`
    * `GET` 课程作业
        * 返回：shallow_homework 列表
    * `POST` 上传新作业
        * 参数：
        ```javascript
        {
            "title": "",
            "body": "",
            "begin_at": "",
            "due_at": "",
            "max_score": 100
        }
        ```
        * 返回：full_homework
        * 权限：本课老师/助教
* `/courses/{id}/homeworks/{number}`
    * `GET` 作业
        * 返回：full_homework
    * `PUT` 更新作业
        * 参数：同 POST 新作业
        * 返回：full_homework
        * 权限：本课老师/助教
    * `DELETE` 删除作业
        * 权限：本课老师/助教

### Submissions

#### TYPE

```javascript
{
  "course_id": "2015-2016-1-30230964-2",
  "homework_number": 5,
  "student_id": "2013011187",
  "created_at": "2016-01-01T22:02:23+08:00",
  "updated_at": "2016-01-01T22:02:23+08:00",
  "marked_at": "2016-01-01T22:02:23+08:00",
  "score": 99,
  "max_score": 100,

  // Only in full type.
  "body": "",
  attachments: [
    {
      "filename": "",
      "size": 32940,
      "url": "https://"
    }
  ],
  "comment": "",
  "comment_attachments": [
    {
      "filename": "",
      "size": 32940,
      "url": "https://"
    }
  ]
}
```

#### ACTIONS

* `/courses/{id}/homeworks/{number}/submissions`
    * `GET` 作业提交情况
        * 返回：shallow_submission 列表
        * 权限：本课老师/助教
* `/courses/{id}/homeworks/{number}/submissions/{student_id}`
* `/courses/{id}/homeworks/{number}/submissions/me`
    * `GET` 获取学生作业
        * 返回：full_submission
        * 权限：本人/本课老师/助教
    * `PUT` 提交/更新提交
        * 参数：使用 `multipart` 上传文件，第一部分为 json，后面部分为附件
        ```javascript
        {
            "body": ""
        }
        ```
        * 返回：full_submission
        * 权限：学生本人
* `/courses/{id}/homeworks/{number}/submissions/{student_id}/check`
    * `PUT` 批改/更新批改
        * 参数：使用 multipart 上传文件，第一部分为 json，后面部分为评语附件(comment-file)
        ```javascript
            {
            "marked": true,
            "score": 90,
            "comment": ""
            }
        ```
        * 返回：full_submission
        * 权限：本课老师/助教