## 添加作品查看页API

添加模板到keepwork modelshare mod数据库

#### 接口调用请求说明：

    HTTP请求方式：POST
    http://keepwork.com/api/mod/modelshare/models/modelshare/add

#### 参数说明：

    |参数           |是否必须|说明
    |username       |是     |模板名称
    |author         |是     |作者名称
    |modelsnumber   |是     |模板编号
    |blocks         |是     |方块数量
    |volume         |是     |方块体积
    |words          |是     |留言

#### 返回说明：
成功时：

    {
        "error": {
            "message": "success",
            "id": 0
    },
        "data": {
            "_id": 53
        }
    }

失败时：

    {
        "error": {
            "id": -1
        }
    }

----------

## 接口二

---------

## 查找数据库数据api

在keepwork modelshare mod数据库查找模板

#### 接口调用请求说明：

    HTTP请求方式：POST
    http://keepwork.com/api/mod/modelshare/models/modelshare/getData

#### 参数说明：

    |参数           |是否必须|说明
    |_id            |是     |数据id

#### 返回说明：

成功时：

    {
       "error": {
            "message": "success",
            "id": 0
        }
    }
失败时：

    {
        "error": {
            "id": -1
        }
    }

----------

## 接口三

----------

## 修改作品查看页数据api

修改模板并添加到keepwork modelshare mod数据库

#### 接口调用请求说明：

    HTTP请求方式：POST
    http://keepwork.com/api/mod/modelshare/models/modelshare/modify

#### 参数说明：

    |参数           |是否必须|说明
    |username       |是     |模板名称
    |author         |是     |作者名称
    |modelsnumber   |是     |模板编号
    |blocks         |是     |方块数量
    |volume         |是     |方块体积
    |words          |是     |留言
    |_id            |是     |数据id

#### 返回说明：

成功时：

    {
       "error": {
            "message": "success",
            "id": 0
        }
    }
失败时：

    {
        "error": {
            "id": -1
        }
    }

----------

## 接口四

----------

## 删除作品查看页数据api

从keepwork modelshare mod数据库中删除该模板数据

#### 接口调用请求说明：

    HTTP请求方式：POST
    http://keepwork.com/api/mod/modelshare/models/modelshare/delete

#### 参数说明：

    |参数           |是否必须|说明
    |username       |是     |模板名称
    |author         |是     |作者名称
    |modelsnumber   |是     |模板编号
    |blocks         |是     |方块数量
    |volume         |是     |方块体积
    |words          |是     |留言
    |_id            |是     |数据id

#### 返回说明：

成功时：

    {
       "error": {
            "message": "success",
            "id": 0
        }
    }
失败时：

    {
        "error": {
            "id": -1
        }
    }
