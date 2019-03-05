This query determine if you have privileges

**@POST /api/values/getrole**
```json
{
    "Email": "r@mail.ru",
    "Password": "asdasd"
}
```

### Server Answer example

Status 403 Forbidden // So you are not available this request


Information | Value
------------ | -------------
x-api-version | 1.0
Authorization | Bearer [access_token](https://github.com/rugged-bl/InWords/wiki/Auth-token)
