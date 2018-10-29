Authorize access only

Just send the server_ids array that you have on your device and the server will return the server_id of the words that have been deleted and a list of new words.

### Sample

POST /api/sync/pullwordpairs
```json
[1,2,3,4,5,6,7]
```

#### Server Answer
```json
{
    "removedServerIds": [
        0,
        1,
        2
    ],
    "addedWords": [
        {
            "wordForeign": "английский",
            "wordNative": "english",
            "id": 0,
            "serverId": 15
        },
        {
            "wordForeign": "мир",
            "wordNative": "world",
            "id": 0,
            "serverId": 16
        }
    ]
}
```
[C# code class model](https://github.com/rugged-bl/InWords/blob/master/WebApi/InWords.WebApi/InWords.Transfer.Data/Models/WordTranslation.cs)