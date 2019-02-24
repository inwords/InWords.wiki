To register, you must send your username and password.

**@POST /api/auth/registr_ation**
```json
{
    "Email": "r@mail.ru",
    "Password": "asdasd"
}
```

### Server Answer example
```json
{
   "access_token": "eyJhbGciOiJIUzI1NiIs",
   "email": "r1@mail.ru"
}

```

Information | Value
------------ | -------------
x-api-version | 1.0
Allow anonimoisly | yes


### Java code example
```java
@POST("/api/auth/token")
Observable<AuthToken> getToken(@Header("Authorization") String credentials);
```