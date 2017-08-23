## 添加模板API
添加模板到keepwork modelshare mod数据库

#### 接口调用请求说明：
    HTTP请求方式：POST
    http://keepwork.com/api/mod/modelshare/models/modelshare/add

#### 参数说明：
    |参数           |是否必须|说明
    |name          |是     |模板名称

#### 返回说明：

成功时：

    {
        "error": {
            "message": "success",
            "id": 0
    },
    "data": {
        "model": "name", 
    }

失败时：

    {
        "error": {
            "message": "密码错误",
            "id": -1
        }
    }

-----

## 接口二
