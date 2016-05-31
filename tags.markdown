## Tagi

#### POST '/list/{listId}/client/{clientId}/tags'
```
{
    "name": "Tag name",
    "color": 1
}
```
dodanie taga do klienta:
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
usunięcia taga:
```
{
    "status": "ok"
}
```