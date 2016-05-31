## Kategorie

#### GET '/list/{listId}/categories'
zwraca kategorie konkretnej listy:
```
{
    "status": "ok",
    "data": [
        {
            "id": 18,
            "name": "Category1",
            "createdAt": {
                "date": "2016-05-30 14:05:43",
                "timezone_type": 3,
                "timezone": "Europe/Berlin"
            }
        },
        {
            "id": 19,
            "name": "Category2",
            "createdAt": {
                "date": "2016-05-30 14:05:51",
                "timezone_type": 3,
                "timezone": "Europe/Berlin"
            }
        }
    ]
}
```
#### POST '/list/{listId}/categories'
``{"name": "Category 3"}``

  
dodanie kategorii:
```
{
    "status": "ok",
    "data": {
        "id": 20,
        "name": "Category 3",
        "createdAt": {
            "date": "2016-05-30 14:07:37",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        }
    }
}
```
#### PUT '/list/{listId}/categories/{categoryId}'
``{"name": "Category 3 1"}``


```
{
    "status": "ok",
    "data": {
        "id": 20,
        "name": "Category 3 1",
        "createdAt": {
            "date": "2016-05-30 14:07:37",
            "timezone_type": 3,
            "timezone": "Europe/Berlin"
        }
    }
}
```
#### DELETE '/list/{listId}/categories/{categoryId}'
usunięcie kategorii:
```
{
    "status": "ok"
}
```