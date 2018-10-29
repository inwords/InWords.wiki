A Web API is an application programming interface for either a web server or a web browser. It is a web development concept, usually limited to a web application's client-side (including any web frameworks being used), and thus usually does not include web server or browser implementation details such as SAPIs or APIs unless publicly accessible by a remote web application. [Wiki](https://en.wikipedia.org/wiki/Web_API)

### interface

#### [Auth token](https://github.com/rugged-bl/InWords/wiki/Auth-token)
Post **Header BasicAuth**
      
      api/auth/Token

#### [Add account](https://github.com/rugged-bl/InWords/wiki/Registration)
Post **RegistrationData**
      
      api/auth/Registration

#### Change user info
Put **UserInfo**
      
      api/User

#### Test auth
      
      api/values/GetRole

#### [Add WordTranslations](https://github.com/rugged-bl/InWords/wiki/Words-AddPair)
      
      api/words/addpair

#### [Delete WordTranslations](https://github.com/rugged-bl/InWords/wiki/Words-deletepair)
      
      api/words/deletepair
about WordTranslation class


#### [PullWordPairs](https://github.com/rugged-bl/InWords/wiki/Sync_Word_pairs)
      
      api/sync/pullwordpairs
