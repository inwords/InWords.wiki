Authorize access only

put array of server_id wordpair

### Sample

POST /api/sync/pullwordpairs
```json
[1,2,3,4,5,6,7]
```

#### Server Answer

int - count of deleted words.

[C# code class model](https://github.com/rugged-bl/InWords/blob/master/WebApi/InWords.WebApi/InWords.Transfer.Data/Models/WordTranslation.cs)