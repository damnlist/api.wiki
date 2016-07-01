## Tags

#### POST '/list/{listId}/client/{clientId}/tags'
```
{
    "name": "Tag name",
    "color": 1
}
```
adding tag to client:
```
{
    "status": "ok",
    "data": {
        "id": 42,
        "name": "Tag name",
        "color": 1
    }
}
```
#### DELETE '/list/{listId}/client/{clientId}/tags/{tagId}'
removing tag:
```
{
    "status": "ok"
}
```