## Support

#### GET '/list/{listId}/client/{clientId}/support'
pobranie listy wiadomości:
```
{
    "status": "ok",
    "data": [
        {
            "id": 442,
            "user": {
                "id": 1,
                "name": "Administrator",
                "avatar": "http://avatar.damnlist.com/avatar?text=Administrator"
            },
            "content": "test2",
            "solving": false,
            "createdAt": {
                "date": "2016-05-31 09:19:15",
                "timezone_type": 3,
                "timezone": "Europe/Berlin"
            }
        },
        {
            "id": 441,
            "user": {
                "id": 1,
                "name": "Administrator",
                "avatar": "http://avatar.damnlist.com/avatar?text=Administrator"
            },
            "content": "test1",
            "solving": false,
            "createdAt": {
                "date": "2016-05-31 09:19:11",
                "timezone_type": 3,
                "timezone": "Europe/Berlin"
            }
        }
    ]
}
```
#### POST '/list/{listId}/client/{clientId}/support'
```
{
	"content": "test 3"
}
```
dodanie wiadomości:
```
{
    "status": "ok",
    "data": {
        "id": 443,
        "user": {
            "id": 1,
            "name": "Administrator",
            "avatar": "http://avatar.damnlist.com/avatar?text=Administrator"
        },
        "content": "test 3",
        "solving": false,
        "createdAt": {
            "date": "2016-05-31 09:21:21",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        }
    }
}
```
#### DELETE '/list/{listId}/client/{clientId}/support/{supportId}'
usunięcie wiadomości:
```
{
    "status": "ok"
}
```
#### PUT '/list/{listId}/client/{clientId}/support/solve'
oznaczenie support jako rozwiązany:
```
{
    "status": "ok"
}
```