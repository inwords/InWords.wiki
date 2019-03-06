A Web API is an application programming interface for either a web server or a web browser. It is a web development concept, usually limited to a web application's client-side (including any web frameworks being used), and thus usually does not include web server or browser implementation details such as SAPIs or APIs unless publicly accessible by a remote web application. [Wiki](https://en.wikipedia.org/wiki/)

User Api interface | URL | description 
------------ | ------------- | -------------
[User registration](https://github.com/rugged-bl/InWords/wiki/Registration) | @POST api/auth/Registration | Use register new users
[Authorization token](https://github.com/rugged-bl/InWords/wiki/Auth-token) | @POST api/auth/Token | Use to get token
[Update user info](https://github.com/rugged-bl/InWords/wiki/Change-user-info) | @PUT api/User | Use to update information about authorized user 
[Get user info](https://github.com/rugged-bl/InWords/wiki/get-user-info) | @GET /api/Users/{id} | ...
[Test admin rules](https://github.com/rugged-bl/InWords/wiki/Test-admin-rules) | @GET api/values/GetRole | ...
[Check request version](https://github.com/rugged-bl/InWords/wiki/Check-request-version) | @GET api/values/version | ...

***
Words api interface| URL | description 
------------ | ------------- | -------------
[Add Word translations](https://github.com/rugged-bl/InWords/wiki/Words-AddPair) | @POST api/words/addpair | add words and translations to the user's personal dictionary
[Delete WordTranslations](https://github.com/rugged-bl/InWords/wiki/Words-deletepair) | @POST api/words/deletepair | Remove a word and its translation from the user's dictionary
[PullWordPairs](https://github.com/rugged-bl/InWords/wiki/Sync_Word_pairs) | @POST api/sync/pullwordpairs | Download missing words from the server to the dictionary
***
Game api interface| URL | description 
------------ | ------------- | -------------
Add game pack | @POST api/Game/AddGamePack | ...
Get games info | @GET api/Game/GameInfo | ...
Get game by id | @GET api/Game/id | ...
Get level by id | @GET api/Game/level/{id} | ...