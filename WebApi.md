A Web API is an application programming interface for either a web server or a web browser. It is a web development concept, usually limited to a web application's client-side (including any web frameworks being used), and thus usually does not include web server or browser implementation details such as SAPIs or APIs unless publicly accessible by a remote web application. [Wiki](https://en.wikipedia.org/wiki/)

User Api interface | url | description 
------------ | ------------- | -------------
[User registration](https://github.com/rugged-bl/InWords/wiki/Registration) | @POST api/auth/Registration | Use register new users
[Authorization token](https://github.com/rugged-bl/InWords/wiki/Auth-token) | @POST api/auth/Token | Use to get token
Change user info | @PUT api/User | ...
[Test admin rules](https://github.com/rugged-bl/InWords/wiki/Registration) | @GET api/values/GetRole | ...

***
Words api interface| url | description 
------------ | ------------- | -------------
[Add Word translations](https://github.com/rugged-bl/InWords/wiki/Words-AddPair) | @POST api/words/addpair | add words and translations to the user's personal dictionary
[Delete WordTranslations](https://github.com/rugged-bl/InWords/wiki/Words-deletepair) | @POST api/words/deletepair | Remove a word and its translation from the user's dictionary
[PullWordPairs](https://github.com/rugged-bl/InWords/wiki/Sync_Word_pairs) | @POST api/sync/pullwordpairs | Download missing words from the server to the dictionary
***
Game api interface| url | description 
------------ | ------------- | -------------
[Add game pack](https://github.com/rugged-bl/InWords/wiki/) | @POST api/Game/AddGamePack | ...
[Get games info](https://github.com/rugged-bl/InWords/wiki/) | @GET api/Game/GameInfo | ...
[Get game by id](https://github.com/rugged-bl/InWords/wiki/Sync_Word_pairs) | @GET api/Game/id | ...
[Get level by id](https://github.com/rugged-bl/InWords/wiki/) | @GET api/Game/level/{id} | ...