## 添加作品查看页API

添加模板到keepwork modelshare mod数据库

#### 接口调用请求说明：

    HTTP请求方式：POST
    http://keepwork.com/api/mod/modelshare/models/modelshare/add

#### 参数说明：

    |参数           |是否必须|说明
    |templateName   |是     |模板名称
    |blocks         |是     |方块数量
    |volume         |是     |方块体积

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

## 查找数据库数据api

在keepwork modelshare mod数据库查找模板

#### 接口调用请求说明：

    HTTP请求方式：POST
    http://keepwork.com/api/mod/modelshare/models/modelshare/getOne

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

---------

## 列表查找数据库数据api

在keepwork modelshare mod数据库查找列表

#### 接口调用请求说明：

    HTTP请求方式：POST
    http://keepwork.com/api/mod/modelshare/models/modelshare/getList

#### 参数说明：

    |参数           |是否必须|说明
    |limit          |是     |当前显示列表数
    |skip           |是     |跳过多少列表数

#### 返回说明：

成功时：

    {
    "error": {
        "message": "success",
        "id": 0
    },
    "data": [
        {
            "isShare": 1,
            "templateName": "1234aa",
            "volume": "321",
            "modelsnumber": "10000000029",
            "username": "testv11",
            "blocks": 12345,
            "_id": 86
        },
        {
            "isShare": 1,
            "templateName": "1234aa",
            "volume": "321",
            "modelsnumber": "10000000030",
            "username": "testv11",
            "blocks": 12345,
            "_id": 87
        },
        {
            "isShare": 1,
            "templateName": "1234aa",
            "volume": "321",
            "modelsnumber": "10000000031",
            "username": "testv11",
            "blocks": 12345,
            "_id": 88
        },
        {
            "isShare": 1,
            "templateName": "1234aa",
            "volume": "321",
            "modelsnumber": "10000000032",
            "username": "testv11",
            "blocks": 12345,
            "_id": 89
        },
        {
            "isShare": 1,
            "templateName": "1234aa",
            "volume": "321",
            "modelsnumber": "10000000033",
            "username": "testv11",
            "blocks": 12345,
            "_id": 90
        },
        {
            "isShare": 1,
            "templateName": "1234aa",
            "volume": "321",
            "modelsnumber": "10000000034",
            "username": "testv11",
            "blocks": 12345,
            "_id": 91
        }
    ]}
失败时：

    {
        "error": {
            "message": "server inner error",
            "id": 1
        }
    }  


----------

## 修改作品查看页数据api

修改模板并添加到keepwork modelshare mod数据库

#### 接口调用请求说明：

    HTTP请求方式：POST
    http://keepwork.com/api/mod/modelshare/models/modelshare/modify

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

## 删除作品查看页数据api

从keepwork modelshare mod数据库中删除该模板数据

#### 接口调用请求说明：

    HTTP请求方式：POST
    http://keepwork.com/api/mod/modelshare/models/modelshare/delete

#### 参数说明：

    |参数           |是否必须|说明
    |modelsnumber   |是     |模板编号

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
