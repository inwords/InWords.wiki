To add a user in the system, a simple registration form token is used. 
Goes POST with the diagram from the body (FromBody).

```json
{
    "Email": "Email@mail.ru",
    "Password": "!secret"
}
```

To add an account you need to send a request to:

	http://chatqq.ru/api/auth/registration

### Sample
```java
@POST("/api/auth/token")
Observable<AuthToken> getToken(@Header("Authorization") String credentials);
```
//todo credentials explanation