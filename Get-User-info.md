This query determine if you have privileges

**@GET /api/Users/{id}**

Information | Value
------------ | -------------
x-api-version | 1.0
Authorization | Bearer [access_token](https://github.com/rugged-bl/InWords/wiki/Auth-token)

### Server Answer example
(_Requested /api/Users/20_)
```json
{
   "userID": 20,
   "nickName": "Yournick",
   "avatarPath": null,
   "expirience": 0,
   "account": null
}
```
