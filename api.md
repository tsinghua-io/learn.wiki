API Document
================

## Header

### ROOT URL

    api.learn.tsinghua.edu.cn/v1

### 多语言支持

使用 HTTP Header 中的 `Accept-Language`。

- `zh-CN` 简体中文
- `en` 英文

### Authentications

使用 HTTP basic authentications。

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


## 资源

### User

#### 类型

```javascript
{
    "id": "<学号>",
    "name": "<名字>",
    "department": "<院系>",
    "type": "undergraduate",  // master, phd, teacher
    "class": "<班级>", // 可能为null
    "gender": "male",  // female, unknown
    "email": "<email>", // 可能为null
    "phone": "<phone number>" // 可能为null
}
```

#### 操作

* `/users/me`
    * `GET` 获取本人信息
    * `PUT` 更新本人信息
    ```javascript
    {
        "email": "<new_email>",
        "phone": "<new_phone_number>"
    }
    ```
* `/users/{id}/teaching`
    * `GET` 所教课程列表
* `/user/{id}/coteach`
    * `GET` 合教课程列表
* `/users/{id}/attending`
    * `GET` 上的课的课程列表
* `/users/{id}/assisting`
    * `GET` 担任助教的课程列表

### Course

#### 类型

```javascript
{
    "id": "2015-2016-1-30230964-2",
    "name": "通信与网络",
    "teacher": <User>,
    "school_year": "2015-2016",
    "semester": "autumn",  // spring, summer, winter
    "course_number": "30230783",
    "course_sequence": "1",
    "credit": 2,
    "hour": 16,
    "description": "...",
    "students_count": 128
}
```

#### 操作

* `/courses/{id}`
    * `GET` 获取课程信息
    * `PUT` 修改课程信息 `本课老师/被赋予了该权限的助教`
    ```javascript
    {
        "description": "...",
        // 是不是需要参考教材等
    }
    ```
* `/courses/{id}/teachers`
    * `GET` 该课教师列表
* `/courses/{id}/assistants`
    * `GET` 该课助教列表
* `/courses/{id}/students`
    * `GET` 该课学生列表 `本课老师，助教`

### Announcements

#### Type

```javascript
{
    "id": "1419567112453",
    "course_id": "2015-2016-1-30230964-2",
    "title": "第一讲 课件更新已上传",
    "owner": <User>,
    "created_at": "",
    "important": false,
    "body": ""
}
```

#### 操作

* `/courses/{course_id}/announcements`
    * `GET` 该课公告列表
    * `POST` 发布新公告 `本课老师/被赋予该权限的助教`
    ```javascript
    {
        "title": "",
        "body": "",
        "important": false
    }
    ```
* `/courses/{course_id}/announcements/{id}`
    * `GET` 获取公告
    * `PUT` 更新公告 `本课老师/被赋予该权限的助教`
    ```javascript
    {
        "title": "",
        "body": "",
        "important": false
    }
    ```
    * `DELETE` 删除公告 `本课老师/被赋予该权限的助教`

### File

#### 类型

```javascript
{
    "id": "1994990198_2014-2015-1-10430801-0_KJ_1413515241",
    "course_id": "2015-2016-1-30230964-2",
    "category": ["电子资源"],
    "title": "",
    "description": "",
    "filename": "",
    "size": 34580,
    "url": "https://"
    "created_at": "2016-01-01T22:02:23+08:00",
    "owner": "<name>"
}
```

#### 操作

* `/courses/{course_id}/files`
    * `GET` 文件列表
    * `POST` 使用 `multipart` 上传新文件，第一部分为 json，第二部分为文件 `本课老师/助教`
    ```javascript
    {
        "category": ["电子资源"],
        "title": "",
        "description": "",
        "important": false
    }
    ```
* `/courses/{course_id}/files/{id}`
    * `GET` 下载文件
    * `PUT` 更新文件，方法同 POST 新文件 `本课老师/助教`
    * `DELETE` 删除文件 `本课老师/助教`

### Homework

#### Type

```javascript
{
    "id": "4",
    "course_id": "2015-2016-1-30230964-2",
    "title": "第三次实验报告",
    "created_at": "2016-01-01T22:02:23+08:00",
    "begin_at": "2016-01-01T22:02:23+08:00",
    "due_at": "2016-01-11T23:59:59+08:00",
    "submissions_count": 18,
    "marks_count": 17,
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

#### 操作

* `/courses/{course_id}/homeworks`
    * `GET` 作业列表
    * `POST` 上传新作业 `本课老师/助教`
        ```javascript
        {
            "title": "",
            "body": "",
            "begin_at": "",
            "due_at": "",
            "max_score": 100
        }
        ```
* `/courses/{course_id}/homeworks/{id}`
    * `GET` 作业信息
    * `PUT` 更新作业，方法同 POST 新作业 `本课老师/助教`
    * `DELETE` 删除作业 `本课老师/助教`

### Submission

#### 类型

```javascript
{
    "course_id": "2015-2016-1-30230964-2",
    "homework_id": "5",
    "student_id": "2013011187",
    "created_at": "2016-01-01T22:02:23+08:00",
    "marked_at": "2016-01-01T22:02:23+08:00",
    "score": 99,
    "max_score": 100,

    "body": "",
    attachment: {
        "filename": "",
        "size": 32940,
        "url": "https://"
    },
    "comment": "",
    "comment_attachment": {
        "filename": "",
        "size": 32940,
        "url": "https://"
    }
}
```

#### 操作

* `/courses/{course_id}/homeworks/{homework_id}/submissions`
    * `GET` 作业提交列表 `本课老师/助教`
* `/courses/{course_id}/homeworks/{homework_id}/submissions/{student_id}`
* `/courses/{course_id}/homeworks/{homework_id}/submissions/me`
    * `GET` 获取特定提交 `本人/本课老师/助教`
    * `PUT` 提交/更新提交，使用 `multipart` 上传文件，第一部分为 json，后面部分为附件 `学生本人`
    ```javascript
    {
        "body": ""
    }
    ```
* `/courses/{course_id}/homeworks/{homework_id}/submissions/{student_id}/check`
    * `PUT` 批改/更新批改，使用 multipart 上传文件，第一部分为 json，后面部分为评语附件(comment-file) `本课老师/助教`
    ```javascript
    {
        "marked": true,
        "score": 90,
        "comment": ""
    }
    ```
