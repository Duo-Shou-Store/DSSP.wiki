## 1、Administrator Registration

### 1.1、Request Type and Url

`POST /api/v1/user/admin/auth/register`

### 1.2、Request Params

字段名|类型|可选|说明
-----|---|----|---
account|string|否|account. email or mobile
password|string|否|password. 6-20 length
confirm_password|string|否|confirm password

## 1.3、Request Example

``` json
{
  "account": "mail@example.com",
  "password": "123456",
  "confirm_password": "123456"
}
```

### 1.4、Response
字段名|类型|可选|说明
-----|---|----|---
admin_id|string|帐户id

## 1.5、Response example
``` JSON
{
    "code": 0,
    "msg": "success",
    "data": {
        "admin_id": "131"
    }
}
```
