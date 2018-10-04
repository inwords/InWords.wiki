### Sample

POST /api/words/addpair
_Request body_
```json
[{
   "id":1,
   "WordForeign":"english",
   "WordNative":"английский"
},
{
   "id":2,
   "WordForeign":"world",
   "WordNative":"мир"
}]
```


#### Server Answer
```json
[{
   "id": 1,
   "serverId": 4
},
{
   "id": 2,
   "serverId": 4
}]
```




### Structure

```json
{
   "id":int,
   "WordForeign":"string",
   "WordNative":"string",
   "serverId:int
}
```

id is **your** local base id;

[C# code class model](https://github.com/rugged-bl/InWords/blob/master/WebApi/InWords.WebApi/InWords.Transfer.Data/Models/WordTranslation.cs)

