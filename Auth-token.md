Allow anonimoisly access

To register, you must send your username and password.

**@POST** /api/auth/registration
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

### Java code example
```java
@POST("/api/auth/token")
Observable<AuthToken> getToken(@Header("Authorization") String credentials);
```