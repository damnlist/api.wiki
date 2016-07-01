## Client - assigned categories

#### PUT '/list/{listId}/client/{clientId}/categories'
```
{
    "id": 19 <-- id of assigned category
}
```
return:
```
{
    "status": "ok"
}
```

#### DELETE '/list/{listId}/client/{clientId}/categories/{categoryId}'
removing category from client, return:
```
{
    "status": "ok"
}
```