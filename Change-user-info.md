Used to update user information

**@PUT /api/Users**
```json
{
	"NickName":"NewName",
	"AvatarPath":"https://3.bp.blogspot.com/-9N-iSuwvqwA/VrpecZKqynI/AAAAAAAAACk/n0A_ipjJ40c/s1600/images.png"
}
```

### Server Answer example

Status: 204 NoContent

Information | Value
------------ | -------------
x-api-version | 1.0
Authorization | Bearer [access_token](https://github.com/rugged-bl/InWords/wiki/Auth-token)
