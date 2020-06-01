## 1、Administrator Registration

### 1.1、Request Type and Url

```
POST /api/v1/user/admin/auth/register
```

### 1.2、Request Params

Field|Type|Option|Description
-----|---|----|---
account|string|No|account. email or mobile
password|string|No|password. 6-20 length
confirm_password|string|No|confirm password

### 1.3、Request Example

``` json
{
  "account": "mail@example.com",
  "password": "123456",
  "confirm_password": "123456"
}
```

### 1.4、Response
Field|Type|Description
-----|---|---
admin_id|string|帐户id

### 1.5、Response example
``` JSON
{
    "code": 0,
    "msg": "success",
    "data": {
        "admin_id": "131"
    }
}
```

## 2、Administrator Login (JWT Access Token)


### 2.1、Request Type and Url

```
POST /api/v1/user/admin/auth/jwt/token
```

### 2.2、Request Params

Field|Type|Option|Description
-----|---|----|---
account|string|No|account. email or mobile
password|string|No|password

### 2.3、Request Example

``` json
{
  "account": "mail@example.com",
  "password": "123456"
}
```

### 2.4、Response
Field|Type|Description
-----|---|---
access_token|string|帐户id
expires_in|int|access_token过期时间，单位秒
refresh_expires_in|int|可刷新access_token的过期时间，单位秒

### 1.5、Response example
``` JSON
{
    "code": 0,
    "msg": "success",
    "data": {
        "access_token": "JWT Access Token",
        "expires_in": 7200,
        "refresh_expires_in": 2592000
    }
}
```
