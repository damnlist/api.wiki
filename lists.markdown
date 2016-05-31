## Listy

#### GET '/lists'
pobiera listy użytkownika, odpowiedz:
```
{
    "status": "ok",
    "data": [
        {
            "id": 13,
            "name": "Test list",
            "smsSender": "Damnlist",
            "createdAt": {
                "date": "2016-05-30 13:56:42",
                "timezone_type": 3,
                "timezone": "Europe/Berlin"
            }
        }
    ]
}
```
#### POST '/lists'
```
{"name": "List 2"}
```
dodanie listy, odpowiedz:
```
{
    "status": "ok",
    "data": {
        "id": 14,
        "name": "List 2",
        "smsSender": "Damnlist",
        "createdAt": {
            "date": "2016-05-30 13:58:53",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        }
    }
}
```
#### PUT '/lists/{listId}'
```
{"name": "List 1232"}
```
edycja listy, odpowiedz:
```
{
    "status": "ok",
    "data": {
        "id": 14,
        "name": "List 1232",
        "smsSender": "Damnlist",
        "createdAt": {
            "date": "2016-05-30 13:58:53",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        }
    }
}
```
#### DELETE '/lists/{listId}'
usunięcie listy, odpowiedz:
```
{
    "status": "ok"
}
```