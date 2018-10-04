### Sample
```java
@POST("/api/auth/token")
Observable<AuthToken> getToken(@Header("Authorization") String credentials);
```
//todo credentials explanation